# Daywave · Visión general

[English](README.md)

[![Daywave: una canción compartida cada día](assets/social-card.png)](https://daywave.matiasgaleano.dev)

Daywave publica una canción por día, la misma para todos, con una nota editorial breve sobre por qué fue elegida. Cada edición se hace pública a la medianoche de la zona horaria de quien la visita y queda en un archivo cronológico. Un backend serverless prepara la programación, comprueba que cada canción se pueda escuchar y distribuye cada edición.

**[daywave.matiasgaleano.dev](https://daywave.matiasgaleano.dev)**

## Qué hace

- **Edición diaria:** la canción del día con su número, fecha, nota editorial y funda de disco.
- **Archivo:** todas las ediciones publicadas, de la más reciente a la más antigua y agrupadas por mes, más las ediciones extraordinarias fuera de la serie diaria.
- **Escucha:** el reproductor oficial de Spotify se abre a pedido, con un enlace directo y una playlist anual que suma cada día terminado.
- **Bilingüe y con temas:** español e inglés, tema claro y oscuro, y páginas de privacidad, términos y uso de datos de Spotify.
- **Distribución:** cada edición se publica en Instagram, Facebook y Threads con arte propio de Daywave, y los enlaces de cada edición muestran una Player Card de X.
- **Operación editorial:** un catálogo canónico, reglas de selección deterministas, un banco de reservas y controles cada hora mantienen 30 días programados por delante.

## Repositorios

| Repositorio | Responsabilidad |
| --- | --- |
| [`daywave`](https://github.com/matigaleanodev/daywave) | Web en Angular servida por un Cloudflare Worker, que además resuelve portadas, enlaces de escucha y Player Cards de X |
| [`daywave-api`](https://github.com/matigaleanodev/daywave-api) | API pública de solo lectura, API administrativa protegida, modelo editorial, trabajos programados e infraestructura en AWS CDK |

## Arquitectura

El navegador carga la aplicación estática desde Cloudflare y lee las ediciones de la API pública. Lambdas programadas ejecutan la operación editorial, sincronizan la playlist anual y publican en redes sociales. DynamoDB guarda solo datos propios de Daywave: nada que provenga de Spotify se almacena.

[![Arquitectura de Daywave](diagrams/rendered/daywave-ecosystem.es.svg)](https://matiasgaleano.dev/architecture/daywave/es)

[Diagrama interactivo](https://matiasgaleano.dev/architecture/daywave/es) · [Flujos y decisiones](docs/architecture.es.md) · [Fuentes del diagrama](diagrams/README.es.md)

## Stack

| Capa | Tecnologías |
| --- | --- |
| Web | Angular 22 (standalone, signals), TypeScript, Tailwind CSS 4, Cloudflare Workers |
| API | Node.js 24, TypeScript, Middy, AWS Lambda (ARM64), API Gateway HTTP API |
| Datos y trabajos | DynamoDB, EventBridge Scheduler, SNS, Systems Manager Parameter Store, S3 |
| Infraestructura | AWS CDK v2, GitHub Actions con OIDC |
| Servicios externos | Spotify Web API, MusicBrainz, ListenBrainz, Wikidata, OpenAI, Meta Graph API, Threads API |
