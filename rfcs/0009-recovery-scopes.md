# RFC-0009: Recovery scopes

- **Status:** Draft
- **Date:** 2026-12-01
- **Scope:** Conversation v0 states, endpoint projection, session control frames, fault reports

> **New to Colloq? Read this first.** A Colloq program is one contract for a whole
> conversation between two roles. The compiler derives each side's state machine from it. This
> RFC builds on one small contract, [`examples/generate.colloqconv.json`](../examples/generate.colloqconv.json):
> a client sends a prompt, the server streams tokens until it says `done`, and the client may
> cancel after any token. The `.colloqconv.json` file is the executable form of that contract.
> The [worked example](../docs/example-streaming-cancel.md) shows its text view and runs it
> (about 10 minutes). Then jump to [A complete example](#a-complete-example) below, which shows
> the whole proposal on that one contract before the formal sections.

## Summary

Today every Colloq failure is terminal. A conversation that loses its transport halfway
through ends in a `fail` state, and `transport.uncertain` records that one endpoint cannot
know how far its peer got. This RFC adds a **recovery scope**: a region of the conversation
that both roles enter with a checkpoint, leave only through a commit barrier, and roll back
to a declared rescue path when a declared failure occurs inside it. The design follows the
`checkpoint`/`rescue` blocks of Chorex, adapted to two independent hosts with no shared
supervisor.

## A complete example

This section walks through the proposal end to end. Nothing in it runs yet; the outputs show
what the prototype should print once the RFC is implemented.

### 1. The contract today

The text view of `examples/generate.colloqconv.json`, with the state IDs of the JSON file as
comments:

```colloq
conversation Generate(prompt: Prompt) -> stream<Token> {
    roles client, server

    client -> server: prompt within 20ms          // state "start"

    loop {
        choice server {                           // state "decide"
            done  { end }                         // state "end"
            token {
                server -> client: Token           // state "emit-token"
                choice client {                   // state "client-action"
                    continue { }
                    cancel   { cancel client -> server generation; end }   // state "cancel"
                }
            }
        }
    }
}
```

In the JSON file every one of these states also has an `on_failure` map. For example, `start`
maps `transport.reset` to the `fail` state `transport-reset`. So today, if the link resets
after three tokens, both sides end in `fail`. The client holds three tokens and cannot tell
if they are a complete answer.

### 2. The contract with a recovery scope

The RFC adds one top-level field. The contract itself does not change:

```json
"recovery_scopes": [
  {
    "id": "generate-retry",
    "entry": "start",
    "exit": "end",
    "rescue": "start",
    "recover_on": ["transport.reset", "transport.timeout", "transport.uncertain"],
    "attempts": 3,
    "reconnect": "2s",
    "durability": "memory",
    "on_exhausted": "transport-failed"
  }
]
```

Read it as: "the region from `start` up to `end` is one unit. If the link resets, times out
or becomes uncertain inside it, reconnect within 2 s, roll both sides back to `start`, and try
again, at most 3 times. After that, fail as `transport-failed`."

In the text view the region is everything from the prompt to `end`:

```colloq
conversation Generate(prompt: Prompt) -> stream<Token> {
    roles client, server

    // recovery scope "generate-retry" begins: both sides save a checkpoint
    client -> server: prompt within 20ms
    loop { ... unchanged ... }
    // recovery scope ends at "end": both sides exchange scope.commit before they finish
}
```

(The comments mark the region. This RFC does not propose a text syntax for scopes.)

### 3. What happens when the link resets after three tokens

1. Both sides enter `start` and save a checkpoint: scope `generate-retry`, attempt 1, trace
   position 0, and a snapshot of handler state. The client's snapshot is an empty token buffer.
2. The prompt goes out. The server streams token 1, 2, 3.
3. The link resets while the server sends token 4. Inside the scope this is not a `fail`
   anymore.
4. The client reconnects within 2 s. Its session preface says
   `resume: {conversation_instance, scope: "generate-retry", attempt: 1}`.
5. The server answers **not committed**: it has not passed `end`.
6. Both sides restore their checkpoint. The client's token buffer is empty again. Both go to
   `rescue`, which is `start`, as attempt 2.
7. The client resends the prompt, the server streams to `done`, and both sides reach `end`.
8. At `end` each side sends `scope.commit("generate-retry", 2, trace_hash)` and waits for the
   peer's. The hashes match, so both finish.

The report keeps the rolled-back attempt, tagged, and adds the new `attempts` field:

```text
attempt 1  data client -> server: prompt
attempt 1  select by server: token
attempt 1  data server -> client: token      (x3)
attempt 1  rolled back: transport.reset
attempt 2  data client -> server: prompt
attempt 2  select by server: token / done ...
attempt 2  committed
attempts: { "generate-retry": 2 }    result: end
```

### 4. What happens when the commit itself is lost

This is the hard case. The server finishes the stream, both sides reach `end`, and the server
sends its commit. The client receives it and sends its own commit, but that frame is lost
before the server reads it, and the link drops.

- The client holds the server's commit and its own. It has passed `end`.
- The server holds only its own commit. It waits at `end`.

The server reconnects and sends `resume ... attempt: 2`. The client answers **committed**. The
client only commits after it holds the server's commit, and the server only sends its commit
when its body is done. So the server knows its own body was complete, and it also passes `end`.
Nobody rolls back, and the client does not get the answer twice.

There is one catch in this example. Here `exit` is `end`, so once the client passes `end` its
conversation is over, and Runtime semantics says a commit record is kept only "until the
conversation ends". Read literally, the client has already dropped the record when the server's
resume arrives, and the server ends in `scope.unresolved`. For the answer above to hold, a
commit record at `end` has to outlive the conversation for at least `reconnect`. This is listed
under Open questions.

If the server cannot reach the client within `reconnect`, it ends in `scope.unresolved`, a new
terminal failure. A restarted client (process crash, not only a lost link) can answer the resume
only with `durability: durable`.

## Motivation and concrete workloads

`docs/runtime.md` lists "retries, reconnects, recovery branches, or distributed failure
agreement" as missing, and names "recovery transitions rather than terminal failures only"
as the next runtime experiment. Three workloads need it now.

**Token generation over a flaky link.** In `examples/generate.colloqconv.json` the server
streams tokens until it chooses `done`. If the link resets after three tokens, the client
holds a partial answer and the conversation fails. A retry at the application level resends
the prompt, but the client has to know by hand that its token buffer is now stale.

**A reconnect after a process restart.** RFC-0003 says a deployment restart does not advance
an endpoint machine. Today that means a restarted server simply loses the conversation. The
contract has no way to say where it may resume.

**Regeneration under load.** Colloq's goal is that the code behind an endpoint can be
regenerated from the contract and swapped in. A swap is safe only at a point where the
endpoint's state is a known checkpoint. Recovery scopes give the contract those points.

## Non-goals

- No general consensus. Scopes give two roles agreement about one region, not agreement
  across arbitrary partitions.
- No more than two roles. Conversation v0 has exactly two; multiparty barriers are future
  work.
- No undo of external effects. A scope rolls back conversation state and declared local
  state, not a payment that a handler already sent to a third party.
- No nested scopes in this revision.

## Decision and terminology

- **Recovery scope.** A named region of states with one `entry` state, one `exit` state, one
  `rescue` state, a set of `recover_on` failure IDs and an `attempts` limit.
- **Body.** The states reachable from `entry` without passing through `exit`.
- **Checkpoint.** What each endpoint records on entering the scope: scope ID, attempt
  number, trace position and an opaque snapshot of handler state.
- **Commit barrier.** The exchange at `exit`. Neither role moves past `exit` until it holds
  the peer's commit for the same scope and attempt.
- **Rescue.** The state both roles jump to after a rollback. It may be `entry` itself, which
  makes the scope a plain retry.
- **Attempt.** A counter that starts at 1 and increases on every rollback.

## Static semantics

Conversation v0 gains an optional top-level array `recovery_scopes`. The checker:

1. Rejects a scope whose `entry`, `exit` or `rescue` does not name a state.
2. Computes the body and rejects it if any non-failure edge leaves the body to a state other
   than `exit`. A body has exactly one way out.
3. Rejects a body state that also maps a `recover_on` failure in its own `on_failure`. The
   scope owns that failure; two routes would be ambiguous.
4. Rejects a `rescue` state that is outside the body and not `entry`, unless every path from
   it reaches `exit` or a `fail` state. Rescue must rejoin the conversation or end it.
5. Rejects overlapping bodies and a scope whose body contains another scope's `entry`.
6. Requires `on_exhausted`, a `fail` state reached when `attempts` is used up, whose failure
   ID is declared.

`retryable` on a failure definition describes the transport operation, not the
conversation. A scope may recover a failure marked `retryable: false`, such as
`transport.reset`, because it reconnects and rolls back instead of repeating the operation.

Projection copies the scope to each endpoint machine. Each endpoint gets the same entry,
exit, rescue and limit, so both sides agree on the region without exchanging it at runtime.
The scope is part of the conversation's semantic hash.

## Runtime semantics

**Entry.** On entering `entry`, each endpoint records its checkpoint. Handlers expose a
`snapshot()` and `restore(snapshot)` pair; a handler without state returns an empty snapshot.

**Commit barrier.** On reaching `exit`, an endpoint sends a `scope.commit(scope, attempt,
trace_hash)` control frame and waits. It moves past `exit` only after it has the peer's
commit for the same scope and attempt and the two trace hashes match. It then keeps a commit
record for the scope until the next scope commits or the conversation ends.

**Rollback.** When a `recover_on` failure occurs inside the body, the endpoint keeps its
checkpoint and tries to reach the peer within the scope's `reconnect` deadline. On reconnect
the session preface carries `resume: {conversation_instance, scope, attempt}`. The peer
answers with one of two facts:

- **committed:** the peer already holds this endpoint's commit and moved past `exit`. The
  peer commits only after it receives our commit, and we send our commit only when our body
  is done, so our body is done too. The endpoint proceeds past `exit` without rollback.
- **not committed:** the peer has not moved past `exit`. Both endpoints restore their
  checkpoints, increase the attempt and enter `rescue`.

This rule removes `transport.uncertain` inside a scope. An endpoint may not know how far its
peer got, but it knows the peer did not leave the scope without its commit.

**Exhaustion.** When the attempt limit is used up, or the peer cannot be reached within
`reconnect`, both endpoints that can still act go to `on_exhausted`. An endpoint that never
reconnects ends in a new standard failure, `scope.unresolved`, which is terminal.

**Restarted processes.** A scope declares `durability: memory` or `durability: durable`.
With `memory`, a checkpoint survives a lost link but not a process crash. With `durable`, the
endpoint writes the checkpoint before it acts on the first body state, so a restarted process
with a new `InstanceId` (RFC-0001) can answer a `resume`. The first implementation is
`memory` only.

**Control frames.** `scope.commit`, `scope.resume` and their answers are control frames,
like the QUIC close handshake: they are not semantic transitions. Reports record them in a
separate `recovery` list.

**Traces.** A rolled-back attempt stays in the trace, tagged with its attempt number.
`semantic_trace_equivalent` compares the trace of the last attempt. A new report field,
`attempts`, records how many attempts each scope used.

## Failure and security consequences

- **External effects.** A handler that calls an outside service inside a body runs again on
  rollback. Handlers get the attempt number and the RFC-0001 `MessageId` so they can
  deduplicate. A cell that declares a non-idempotent effect inside a body is a checker
  warning in this revision and an error once effects are typed.
- **Reset loops.** An attacker who can reset the link could force repeated rollbacks. The
  `attempts` limit bounds this, and every `resume` is bound to the authenticated channel and
  plan identity like the existing preface.
- **Replay.** A `resume` must name the current conversation instance and attempt. A frame
  for an older attempt is rejected. Fresh nonces wait for RFC-0006.
- **Cost.** Every scope adds one round trip at `exit` and one snapshot at `entry`. Scopes are
  opt-in; a conversation without scopes runs exactly as today.

## Canonical representation

A retry scope around the generation loop in `examples/generate.colloqconv.json`:

```json
"recovery_scopes": [
  {
    "id": "generate-retry",
    "entry": "start",
    "exit": "end",
    "rescue": "start",
    "recover_on": ["transport.reset", "transport.timeout", "transport.uncertain"],
    "attempts": 3,
    "reconnect": "2s",
    "durability": "memory",
    "on_exhausted": "transport-failed"
  }
]
```

After a reset mid-stream, both roles restore their checkpoints. The client's token buffer
is empty again, the client resends the prompt, and the trace shows attempt 1 (rolled back)
and attempt 2 (committed). The body states then drop their `on_failure` entries for the three
recovered failures. [A complete example](#a-complete-example) walks through this run step by step.

The scope ID is `generate-retry`, not `generation`, because the `cancel` state of the same file
already uses `generation` as its cancel scope. A recovery scope and a cancel scope are different
things and should not share a name.

## Compatibility and migration

The field is optional and additive. A conversation without `recovery_scopes` hashes and runs
exactly as before. A peer that does not support scopes rejects a plan that has them, because
the scope is part of the semantic hash; this fails closed at the preface. `colloq_conversation`
stays at `0.1.0` until the schema change lands, then moves to `0.2.0`.

## Alternatives and prior art

- **Chorex** (Wiersdorf and Greenman, *The Art, Science, and Engineering of Programming*,
  2025, <https://lambdaland.org/files/2025_programming_chorex.pdf>). The direct model for
  this RFC: `checkpoint`/`rescue` blocks in the choreography, a checkpoint on entry, an
  "all clear" before actors continue, and a rescue block on crash. Chorex runs a central
  runtime monitor on the BEAM. Colloq has two hosts and no shared supervisor, so the "all
  clear" becomes a two-party commit with a kept commit record.
- **Transport retry or QUIC resumption.** Cheaper, but the transport does not know the
  conversation position, so the client still cannot tell which tokens to drop.
- **Supervisors outside the contract (OTP style).** A supervisor restarts a process but, per
  RFC-0003, a restart does not advance the endpoint machine. Recovery has to be in the
  contract to be checked.
- **Sagas and compensation.** A rescue path can call compensation handlers. This RFC does
  not add a compensation construct.
- **Exceptions in session types** (for example Links, Fowler et al., POPL 2019). Scoped
  failure handling in typed sessions; this RFC adds checkpoints and a commit barrier.

## Testable acceptance criteria

1. The checker rejects each invalid case in Static semantics, with one test per rule.
2. `fault-demo` with a scope: a server send failing at occurrence 2 with
   `transport.reset` ends with `end`, `attempts: 2`, and equal last-attempt trace hashes on
   both sides.
3. The same fault with `attempts: 1` ends in `on_exhausted` on both sides.
4. A commit frame dropped after one side commits resolves as **committed** on reconnect, and
   neither side rolls back.
5. A peer that never reconnects ends in `scope.unresolved` after `reconnect`.
6. `benchmark` reports three variants, as in Chorex Table 1: no scope, scope without
   failure, scope with one rollback.
7. Memory, TCP, QUIC and Iroh pass 2 to 5 with the same results.

## Open questions

- When `exit` is the `end` state, how long does an endpoint keep its commit record after the
  conversation ends? Without a rule, a lost commit frame at `end` leaves the peer in
  `scope.unresolved` (see [A complete example](#a-complete-example), part 4). One candidate:
  keep it for the scope's `reconnect` deadline.
- Should commit frames be semantic transitions, so the trace proves the barrier?
- What is the snapshot format for `durable` scopes, and who stores it?
- Can scopes nest, with an inner rollback that leaves the outer checkpoint alone?
- How does a barrier generalize past two roles without a central monitor?
