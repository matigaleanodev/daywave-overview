# Fuentes del diagrama

[English](README.md)

| Edición | JSON editable | Vista SVG | Visor HTML |
| --- | --- | --- | --- |
| Español | [JSON](daywave-ecosystem.es.architecture.json) | [SVG](rendered/daywave-ecosystem.es.svg) | [HTML](rendered/daywave-ecosystem.es.html) |
| Inglés | [JSON](daywave-ecosystem.en.architecture.json) | [SVG](rendered/daywave-ecosystem.en.svg) | [HTML](rendered/daywave-ecosystem.en.html) |

Los diagramas se generan con [Archify](https://github.com/tt-a1i/archify). GitHub muestra el HTML como código: hay que descargarlo para abrir el visor interactivo en un navegador. [`manifest.json`](manifest.json) registra los archivos de cada edición, su SHA-256 y la revisión de `daywave-api` a la que apuntan las citas.

Cuando cambie la arquitectura, editar ambos JSON juntos, regenerar cada HTML y SVG desde su JSON y actualizar el manifest. Antes, contrastar las relaciones con las [fuentes técnicas](../docs/architecture.es.md#fuentes-técnicas). El runtime de Archify incluido en el HTML está cubierto por [LICENSE.txt](LICENSE.txt).
