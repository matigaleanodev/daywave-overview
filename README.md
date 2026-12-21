# Daywave Platform

[Español](README.es.md)

[![Daywave: one shared song every day](assets/social-card.png)](https://daywave.matiasgaleano.dev)

Daywave publishes one song a day, the same for everyone, with a short editorial note about why it was chosen. Each edition becomes public at midnight in the visitor's own time zone and stays in a chronological archive. A serverless backend prepares the schedule, checks that every song can be played and distributes each edition.

**[daywave.matiasgaleano.dev](https://daywave.matiasgaleano.dev)**

## What it does

- **Daily edition:** the song of the day with its number, date, editorial note and record sleeve.
- **Archive:** every published edition, newest first and grouped by month, plus special editions outside the daily series.
- **Listening:** Spotify's official player opens on demand, with a direct link and a yearly playlist that adds each finished day.
- **Bilingual and themed:** Spanish and English, light and dark themes, and pages on privacy, terms and use of Spotify data.
- **Distribution:** each edition is posted to Instagram, Facebook and Threads with Daywave's own artwork, and edition links show an X Player Card.
- **Editorial operation:** a canonical catalog, deterministic selection rules, a reserve bank and hourly checks keep 30 days scheduled ahead.

## Repositories

| Repository | Responsibility |
| --- | --- |
| [`daywave`](https://github.com/matigaleanodev/daywave) | Angular web app served by a Cloudflare Worker, which also resolves covers, listening links and X Player Cards |
| [`daywave-api`](https://github.com/matigaleanodev/daywave-api) | Public read-only API, protected admin API, editorial model, scheduled jobs and AWS CDK infrastructure |

## Architecture

The browser loads the static app from Cloudflare and reads editions from the public API. Scheduled Lambdas run editorial operations, sync the yearly playlist and publish to social networks. DynamoDB holds Daywave's own data only: nothing that comes from Spotify is stored.

[![Daywave architecture](diagrams/rendered/daywave-ecosystem.en.svg)](https://matiasgaleano.dev/architecture/daywave/en)

[Interactive diagram](https://matiasgaleano.dev/architecture/daywave/en) · [Flows and decisions](docs/architecture.md) · [Diagram sources](diagrams/README.md)

## Stack

| Layer | Technologies |
| --- | --- |
| Web | Angular 22 (standalone, signals), TypeScript, Tailwind CSS 4, Cloudflare Workers |
| API | Node.js 24, TypeScript, Middy, AWS Lambda (ARM64), API Gateway HTTP API |
| Data and jobs | DynamoDB, EventBridge Scheduler, SNS, Systems Manager Parameter Store, S3 |
| Infrastructure | AWS CDK v2, GitHub Actions with OIDC |
| External services | Spotify Web API, MusicBrainz, ListenBrainz, Wikidata, OpenAI, Meta Graph API, Threads API |
