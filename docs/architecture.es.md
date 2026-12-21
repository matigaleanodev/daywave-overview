# Arquitectura

[English](architecture.md) · [Diagrama del sistema](../README.es.md#arquitectura)

## Lectura pública

Un Cloudflare Worker sirve la aplicación Angular como assets estáticos en `daywave.matiasgaleano.dev`. El navegador lee las ediciones directamente de la API pública, una HTTP API de API Gateway de solo lectura con siete rutas `GET` explícitas respaldadas por una Lambda. Cada pedido lleva la zona horaria IANA de quien visita: una edición se hace pública a las 00:00 de esa zona y ninguna ruta, página del historial ni cursor devuelve una fecha posterior. Las ediciones extraordinarias se hacen públicas en su propio instante UTC para todos.

El Worker además responde rutas que la aplicación estática no puede resolver: `/covers` redirige a la portada de una edición, `/listen` abre la canción en Spotify y `/player` sirve la Player Card de X con el embed oficial. Cada una consulta primero a la API pública si la edición es visible, así que una edición futura nunca se filtra por ellas.

## Spotify sin persistencia

Daywave no guarda nada que provenga de Spotify: ni IDs, ni URLs, ni portadas, ni respuestas, en la base de datos, archivos o logs. El catálogo identifica cada grabación con claves propias y las rutas de reproducción resuelven la canción a demanda. La API conserva una resolución en memoria como máximo 10 minutos, el Worker conserva la URL de una portada como máximo una hora y las rutas de escucha no se cachean. Si Spotify no puede resolver una canción, la edición se muestra igual con su contenido propio.

## Modelo editorial

El catálogo canónico identifica canciones con MusicBrainz, ListenBrainz y Wikidata y registra la procedencia de cada dato. Reglas deterministas deciden qué se puede programar: una obra aparece una vez por año editorial, un artista espera 20 días entre canciones, se aplican géneros excluidos y vetos, y ambas notas (español e inglés) deben estar aprobadas. Una fecha que ya es visible en alguna zona horaria nunca cambia de canción.

Un tick horario, disparado por EventBridge Scheduler, ejecuta los pasos editoriales en un orden fijo:

- **Cierre semanal:** protege el lunes a domingo siguiente cada sábado a la noche.
- **Revalidación:** revisa las próximas 30 fechas con las mismas reglas que una asignación y abre una alerta por problema.
- **Disponibilidad:** resuelve cada canción programada 72 y 24 horas antes de que sea visible y guarda solo el veredicto propio de Daywave.
- **Contingencia:** reemplaza una edición protegida que dejó de poder escucharse por la siguiente canción válida del banco de reservas y, después, por una entrada aprobada del catálogo.
- **Banco de reservas:** mantiene hasta siete canciones aprobadas y sin fecha, listas y en orden de prioridad.
- **Curador:** mantiene una programación móvil de 30 días y descubre candidatas con un modelo de lenguaje y las fuentes musicales abiertas. Spotify nunca es una fuente de descubrimiento, y una propuesta solo se programa si cumple todas las reglas.

Un bloqueo impide ticks superpuestos. Un paso que falla abre una alerta y los pasos independientes continúan.

## Distribución

- **Playlist anual:** un trabajo diario agrega solo días que ya terminaron en todas las zonas horarias. Lee la playlist real antes de escribir, adopta las canciones que ya están y nunca quita ni reordena nada por su cuenta.
- **Redes sociales:** un trabajo cada 15 minutos publica cada edición en Instagram, Facebook y Threads cuando su fecha ya empezó en todas partes. Genera arte propio de Daywave, se lo entrega a Meta mediante un enlace temporal de S3 y lleva un registro independiente por canal, así un resultado incierto se reconcilia en lugar de reenviarse.

## Operación y seguridad

Los cambios editoriales pasan por una HTTP API administrativa aparte, con autorización IAM (SigV4) en todas las rutas, sin CORS y con throttling bajo. Las escrituras llevan un ID de pedido, admiten ensayos sin escritura y usan control de versiones, así que repetir un comando es seguro. La operación usa una CLI y colecciones de Bruno contra esa API.

Las credenciales viven en Systems Manager Parameter Store como cadenas seguras, cargadas desde secrets de GitHub. Una política de recursos de la tabla solo acepta escrituras de los roles propios del proyecto, que crea un stack de fundación aparte bajo límites de permisos. Las alarmas de errores de las Lambdas y las alertas editoriales se entregan por SNS.

## Entrega

Ambos repositorios integran mediante ramas `release/x.y.z` hacia `main`. En la API, GitHub Actions se autentica en AWS con OIDC, valida, prepara un change set de CloudFormation y lo aplica, y después publica el tag y la release. La web compila, verifica su salida, despliega el Worker con Wrangler y comprueba el sitio publicado antes de crear la release.

## Fuentes técnicas

- Web: [arquitectura](https://github.com/matigaleanodev/daywave/blob/main/docs/architecture.es.md), [contrato de la API](https://github.com/matigaleanodev/daywave/blob/main/docs/api-contract.es.md), [reproductor y datos de Spotify](https://github.com/matigaleanodev/daywave/blob/main/docs/spotify.es.md) y [despliegue](https://github.com/matigaleanodev/daywave/blob/main/DEPLOYMENT.es.md).
- API: [referencia](https://github.com/matigaleanodev/daywave-api/blob/main/docs/api.es.md), [modelo editorial](https://github.com/matigaleanodev/daywave-api/blob/main/docs/editorial.es.md), [catálogo musical](https://github.com/matigaleanodev/daywave-api/blob/main/docs/catalog.es.md) y [despliegue](https://github.com/matigaleanodev/daywave-api/blob/main/DEPLOYMENT.es.md).
