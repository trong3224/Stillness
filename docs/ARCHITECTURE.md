# Architectural direction

The [product rules](PRODUCT.md) govern behavior. The technology choices and boundaries below are proposals. Phase 00 provides no device measurements, database evaluation or rendering prototype.

## Proposed responsibilities

| Area | Owns | Relationship to the other areas |
| --- | --- | --- |
| Artwork generation | Rules for reconstructing Bloom from stable inputs | Consumes a seed, accumulated active duration, generation parameters and algorithm version. Produces drawable content independently of UI frames and storage. |
| Session state | Whether a session is running and which intervals count | Receives user intent and lifecycle changes. Supplies accumulated active duration for generation and checkpointing. |
| Local persistence | Durable session checkpoints and saved gallery records | Stores the inputs needed to recover progress and reproduce a saved work. Keeps recovery and export independent of network availability. |
| Presentation | Style selection, creative session, gallery and export interactions | Shows session state and renders the work. Sends user actions to the session or gallery rather than deriving progress from frame count. |

Flutter and Dart are proposed, with Android first and practical iOS compatibility. Flutter Canvas and CustomPainter are candidates for the drawing surface. SQLite is the initial local database candidate. Package selection, data layout and service interfaces are deferred until their phases.

## Time, interruption and recovery

Count an interval only while the user has a running session and the application is active in the foreground. Inactivity, backgrounding and device lock pause growth. Motion, touch and device orientation do not gate progress. Restoration must never credit the wall-clock gap between a checkpoint and reopening the app.

The proposed session owner observes Flutter lifecycle changes and measures eligible elapsed time independently of rendering speed. A durable checkpoint would retain the accumulated duration and reconstruction inputs together. Periodic checkpoints during active use and saves at observed transitions could bound loss. A final callback can be skipped on process death. An interrupted write should leave the last durable state usable. The checkpoint cadence and acceptable loss since the last write need review.

## Reproduction and local data

For a given style and algorithm version, identical seed, duration and parameters should reconstruct the same composition. The version identifies the generation rules used when the piece was made. Frame scheduling, reopening the gallery and exporting should not change the composition. Saved works need a compatibility policy if algorithms change. Exact pixel parity across different renderers remains an open question.

## Risks and validation planned for later

| Risk | Evidence to collect in an approved phase |
| --- | --- |
| Lifecycle observation differs between devices and operating systems. A visible app can be inactive, and transitions may be missed during abrupt termination. | In Phase 04, compare counted intervals with observed foreground use during interruption, lock/unlock, app switching and forced process death. Record device, OS and observed limits. Repeat on iOS when practical. |
| An interrupted write could combine new duration with old generation inputs. | Test recovery from a completed checkpoint and an interrupted save, then verify that reopening adds no time. Recheck with the chosen local store in Phase 05. |
| Changes to randomness, parameters or algorithms could alter saved works. | In Phases 03 and 05, compare reconstruction for fixed inputs, including previously saved versions when available. |
| Richer compositions may cost too much to draw or export on target devices. | Measure representative short and long sessions and exports before setting performance budgets. |
