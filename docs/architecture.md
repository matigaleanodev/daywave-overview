# Architecture

[Español](architecture.es.md) · [System diagram](../README.md#architecture)

## Public reading

A Cloudflare Worker serves the Angular app as static assets on `daywave.matiasgaleano.dev`. The browser reads editions straight from the public API, a read-only API Gateway HTTP API with seven explicit `GET` routes backed by one Lambda. Every request carries the visitor's IANA time zone: an edition becomes public at 00:00 in that zone and no route, history page or cursor ever returns a later date. Special editions become public at their own UTC instant for everyone.

The Worker also answers routes that the static app cannot: `/covers` redirects to an edition's cover, `/listen` opens the track on Spotify and `/player` serves the X Player Card with the official embed. Each one first asks the public API whether the edition is visible, so a future edition never leaks through them.

## Spotify without persistence

Daywave stores nothing that comes from Spotify: no IDs, URLs, covers or raw responses, in the database, files or logs. The catalog identifies each recording with its own keys, and the playback routes resolve the track on demand. The API keeps a resolution in memory for at most 10 minutes, the Worker keeps a cover URL for at most one hour, and listening routes are not cached. If Spotify cannot resolve a track, the edition is still shown with its own content.

## Editorial model

The canonical catalog identifies songs through MusicBrainz, ListenBrainz and Wikidata and records the provenance of each value. Deterministic rules decide what can be scheduled: a work appears once per editorial year, an artist waits 20 days between songs, excluded genres and vetoes apply, and both notes (Spanish and English) must be approved. A date that is already visible in any time zone never changes its song.

An hourly tick, triggered by EventBridge Scheduler, runs the editorial steps in a fixed order:

- **Weekly close:** protects the next Monday to Sunday every Saturday evening.
- **Revalidation:** reviews the next 30 dates with the same rules as an assignment and raises one alert per problem.
- **Availability:** resolves each scheduled song 72 and 24 hours before it becomes visible and stores only Daywave's own verdict.
- **Contingency:** replaces a protected edition that became unplayable with the next valid song in the reserve bank, then with an approved catalog entry.
- **Reserve bank:** keeps up to seven approved, undated songs ready, in priority order.
- **Curator:** keeps a rolling 30-day schedule, discovering candidates with a language model and the open music sources. Spotify is never a discovery source, and a proposal is only scheduled if it meets every rule.

A lock prevents overlapping ticks. A failed step raises an alert while the remaining independent steps continue.

## Distribution

- **Yearly playlist:** a daily job adds only days that have already ended in every time zone. It reads the real playlist before writing, adopts tracks already present and never removes or reorders anything on its own.
- **Social networks:** a job every 15 minutes publishes each edition to Instagram, Facebook and Threads once its date has started everywhere. It renders Daywave's own artwork, hands it to Meta through a temporary S3 link and keeps an independent record per channel, so an uncertain result is reconciled instead of resent.

## Operation and security

Editorial changes go through a separate admin HTTP API with IAM (SigV4) authorization on every route, no CORS and low throttling. Writes take a request ID, support dry runs and use version checks, so repeating a command is safe. Operators use a CLI and Bruno collections against that API.

Credentials live in Systems Manager Parameter Store as secure strings, loaded from GitHub secrets. A table resource policy only accepts item writes from the project's own roles, which are created by a separate foundation stack under permission boundaries. Lambda error alarms and editorial alerts are delivered through SNS.

## Delivery

Both repositories integrate through `release/x.y.z` branches into `main`. In the API, GitHub Actions authenticates to AWS with OIDC, validates, prepares a CloudFormation change set and applies it, then publishes the tag and release. The web app builds, verifies its output, deploys the Worker with Wrangler and checks the published site before releasing.

## Technical sources

- Web: [architecture](https://github.com/matigaleanodev/daywave/blob/main/docs/architecture.md), [API contract](https://github.com/matigaleanodev/daywave/blob/main/docs/api-contract.md), [Spotify player and data](https://github.com/matigaleanodev/daywave/blob/main/docs/spotify.md) and [deployment](https://github.com/matigaleanodev/daywave/blob/main/DEPLOYMENT.md).
- API: [reference](https://github.com/matigaleanodev/daywave-api/blob/main/docs/api.md), [editorial model](https://github.com/matigaleanodev/daywave-api/blob/main/docs/editorial.md), [music catalog](https://github.com/matigaleanodev/daywave-api/blob/main/docs/catalog.md) and [deployment](https://github.com/matigaleanodev/daywave-api/blob/main/DEPLOYMENT.md).
