# daywave-platform

## Contexto de trabajo

Si existe un workspace con AGENTS.md en los directorios padre, leerlo explícitamente antes de editar y seguir sus referencias. Una raíz Git anidada puede impedir la herencia automática. Fuera de ese entorno, este archivo y el README deben ser suficientes para trabajar.

## Alcance y fuentes

- Repositorio de documentación de arquitectura; no contiene el runtime del producto.
- README presenta el producto, sus funcionalidades y los repositorios; docs/architecture desarrolla flujos y decisiones.
- diagrams/ contiene las especificaciones Archify en español e inglés, sus HTML y SVG generados y el manifest.
- Confirmar contratos y comportamiento en `daywave` y `daywave-api` antes de cambiar relaciones.
- Conservar nombres de componentes y límites de ownership coherentes con el código.

## Edición y verificación

- Mantener alineadas las versiones inglés/español de README, docs y diagramas.
- Mantener especificación, HTML, SVG y manifest juntos al regenerar un diagrama; no regenerarlo por una edición de texto que no lo modifica.
- Verificar enlaces Markdown locales después de mover o renombrar archivos.
- No hay build/test: revisar el render de Markdown y SVG en GitHub.

## Restricciones

- No añadir código, infraestructura desplegable ni copias de README de otros repos.
- Documentar el estado vigente: sin roadmaps, pendientes, historiales ni resultados de ejecuciones.
- No inferir despliegues o comportamiento productivo a partir de un diagrama.
- Mantener el repo utilizable sin acceso a documentación de un workspace personal.
