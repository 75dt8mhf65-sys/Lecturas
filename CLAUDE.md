# Mapa de lecturas

Web estática con las lecturas del dueño del repositorio. Idioma del proyecto: español.

## Tarea habitual: añadir o actualizar un libro

1. Crea o edita `libros/<slug>.md` con el formato descrito en `README.md`. El slug va en minúsculas, sin tildes y con guiones.
2. La sección `## Reseña` es la voz del usuario: usa sus palabras, arreglando solo puntuación y erratas. No añadas opiniones que no haya dado ni estrellas que no haya dicho. La nota admite medias (2.5).
3. La sección `## Contexto` la escribe Claude: dos o tres frases con datos comprobables sobre el libro. Si no conoces bien el libro, déjala vacía antes que inventar.
4. Los libros de Warhammer (40.000, Crime, Horror…) van en el carril `warhammer`, no en `cf`; un libro que solo está influido por Warhammer se queda en `cf`. En los de Warhammer 40.000 añade `## Trama`: resumen de lo que ocurre, con spoilers, escrito por Claude, que empiece por dónde se sitúa el libro en la cronología del universo. Sirve para que el usuario lo ubique en la línea de libros; la web lo muestra plegado. Apóyate en fuentes (Lexicanum, reseñas) y no inventes lo que no encuentres. Si el usuario pide que le expliques algo del universo que el libro solo apunta, va en `## Trasfondo` (también plegado), sin destripar libros que aún no haya leído.
5. Para ensayo, filosofía o divulgación, añade un esquema en `datos/esquemas.yml` con la clave del slug. Tipos de bloque: `chain` (pasos encadenados), `notes` (ideas sueltas) y `pairs` (tabla de dos columnas).
6. Propón `ideas` (hilos) y `conexiones` con otros libros del repositorio. Una conexión debe apoyarse en un hecho o en algo que el usuario haya dicho en una reseña.
7. Ejecuta `python scripts/construir.py`: valida carriles, hilos y conexiones, y falla con un mensaje claro si algo no cuadra.

## Tarea habitual: añadir un texto al cuaderno

Criterio: un libro va a `libros/` aunque sea de ensayo o de política; un artículo, un número de revista, un folleto o un texto corto va a `cuaderno/`. Si el usuario lee un número entero de una revista, pregúntale si quiere una entrada por número o una por artículo.

1. Crea `cuaderno/<slug>.md` con el formato de `README.md`. El slug no puede coincidir con el de un libro (el script lo comprueba). Si el usuario no dice el mes de lectura, usa el actual.
2. La sección `## Notas` es la voz del usuario, como la reseña: sus palabras y sus conclusiones, arreglando solo puntuación y erratas. Si adjunta su propio resumen o esquema, va aquí como texto o lista, sin añadir nada que no haya dicho.
3. La sección `## Resumen` la escribe Claude: tres a cinco frases con la tesis y el argumento, sacadas del texto que el usuario haya pasado. Si no tienes el texto ni lo conoces bien, déjala vacía antes que inventar.
4. Si el texto argumenta en pasos claros, añade un esquema en `datos/esquemas.yml` con la clave del slug (mismos tipos de bloque que los libros).
5. Propón uno a tres `temas`, reutilizando los que ya existan en `cuaderno/` antes de crear otros nuevos (minúsculas salvo siglas, en singular cuando se pueda). Propón `conexiones` con libros (`libro:`) o con otros textos (`cuaderno:`), con el mismo criterio que en los libros.
6. No copies el artículo en la web: solo el resumen y, como mucho, una cita breve.
7. Ejecuta `python scripts/construir.py`.

## Reglas

- La web es pública. No pongas nombres de terceros ni detalles personales que el usuario no haya querido publicar.
- Un carril o un hilo nuevo se añade en `datos/carriles.yml`. Un carril nuevo necesita además su color `--l-<id>` en `web/plantilla.html`, en los tres bloques de tema (claro, oscuro por sistema y oscuro por `data-theme`).
- No edites `_site/`: se genera.
