# Product

**Stillness** · *Do nothing. Create something.*

Stillness gives a person a quiet place to watch a unique piece of art develop. Time spent with the artwork adds detail. The experience should feel calm, minimal, artistic, personal, organic, premium, unhurried and non-competitive.

## Confirmed experience and MVP scope

A user opens the app, selects an available style and starts a creative session. They can watch the piece develop, pause and resume, or finish at any point. They can save a result to a personal local gallery, revisit it and export it. Bloom, an organic branching artwork, is the first MVP style. A style selection can offer Bloom alone.

Each work grows procedurally from a reproducible seed. More accumulated active session time makes the artwork progressively richer. A user owes the session no minimum duration or completion milestone.

## Confirmed session rules

| Situation | Required behavior |
| --- | --- |
| A session is running and the app is active in the foreground | Grow the artwork and accumulate active time. Holding, moving or touching the phone is allowed. Physical movement has no effect on growth. |
| The user pauses or finishes | Stop accumulating time. Retain the artwork and allow a paused session to resume. |
| The app becomes inactive, goes to the background, or the device locks | Pause growth. Exclude the entire interval outside the active app, even when the artwork is still visible. |
| The user returns after an interruption | Allow resumption from retained progress without penalties or catch-up growth. |
| The process terminates unexpectedly | Preserve the most recent durable checkpoint where technically possible. Recovery must work without assuming that a termination callback was delivered. |

The product does not require accelerometer or gyroscope monitoring. Exact lifecycle signals, checkpoint timing and the resume interaction need validation in later phases.

## Product boundaries

The creative loop, gallery and export must work offline. Exclude a backend, remote database, external AI services, authentication, analytics and tracking. Avoid unnecessary dependencies.

The product is an interactive artwork. Pomodoro timing, productivity measurement, meditation tracking and virtual pet mechanics are outside its purpose. Avoid ads, social feeds, leaderboards, streak penalties, artificial urgency, engagement manipulation, excessive gamification and unnecessary notifications.

## Proposals and future work

The dark visual direction and proposed screens await design review. Export format, resolution, and customization controls are open. Cosmos, Ocean, Geometry, Crystal and Ink are candidate future styles. Adding a style requires a separately approved scope.
