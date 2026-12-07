Meeting Lifecycle State Machine
Diagram specification
**Purpose / need:** Define allowed meeting lifecycle states and operations so API, UI, and persistence use consistent transitions.

**States:** Initial pseudostate → Scheduled (created and awaiting start); Active (host has started; participants may join subject to access policy); Ended (host ended meeting for everyone; terminal); Cancelled (host cancelled before start; terminal). The repository schema currently calls a successful terminal state `Completed`; meeting API documentation uses `Ended`. Resolve this vocabulary mismatch before implementation or show a note “Ended maps to persisted Completed—mapping TBD”. Do not include Waiting as a separate persisted state; it may describe a scheduled room in the UI, not confirmed canonical lifecycle state.

**Transitions:** Initial → Scheduled on `createMeeting`; Scheduled → Active on `host starts` with guard `authorized host`; Scheduled → Cancelled on `host cancels` with guard `authorized host and not started`; Active → Ended on `host ends for everyone` with guard `authorized host`; participant `leave` does not change meeting state (it changes participant session only). Terminal states have no outgoing lifecycle transition.

**Draw steps:** Place Scheduled upper-left, Active center, Ended lower-right, Cancelled lower-left. Add UML initial filled circle and terminal final markers from terminal states if notation convention calls for them. Label every transition with event and guard. Add side note for schema/API naming mismatch.

**Expected structure / academic explanation:** The state machine represents only meeting-level status. It distinguishes a participant leaving from a host ending the meeting and makes the scheduled, active, and terminal transitions explicit.
