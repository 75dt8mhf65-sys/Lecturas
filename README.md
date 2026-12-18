# Lecturas

Mapa interactivo de lo que voy leyendo: un carril por tipo de lectura, una estación por libro, y dos formas de ordenar el tiempo (cuándo lo leí y cuándo se escribió).

## Cómo está organizado

| Carpeta | Qué hay |
|---|---|
| `libros/` | Un archivo Markdown por libro: datos arriba, reseña y contexto debajo |
| `cuaderno/` | Un archivo por artículo, número de revista o texto breve: no van en el mapa |
| `datos/carriles.yml` | Los carriles del mapa y los hilos de ideas |
| `datos/esquemas.yml` | Los esquemas de los ensayos, por libro |
| `web/plantilla.html` | La página del mapa |
| `scripts/construir.py` | Junta todo y genera la web |

Cada cambio en la rama `main` vuelve a construir y publicar la web.

## Añadir un libro

Cada ficha tiene su propio enlace: la dirección del mapa seguida de `#` y el nombre del archivo, por ejemplo `https://75dt8mhf65-sys.github.io/Lecturas/#the-hollow-mountain`. Al abrir una ficha, la barra de direcciones ya muestra ese enlace.

Crea `libros/nombre-del-libro.md` (minúsculas, sin tildes, con guiones):

```markdown
---
titulo: La montaña mágica
autor: Thomas Mann
estado: leido          # leido o pendiente
leido: 2027-03         # año o año-mes
escrito: 1924          # negativo para antes de Cristo
nota: 4                # de 1 a 5 (admite medias: 2.5), opcional
carril: literatura     # uno de datos/carriles.yml
ideas: [culpa, dios]   # hilos de datos/carriles.yml, opcional
lengua: alemán
paginas: 936
isbn: '9788435009126'  # para la portada
conexiones:            # opcional
- libro: asi-hablo-zaratustra
  texto: Por qué se relacionan.
---

## Reseña

Lo que me ha parecido.

## Contexto

Nota breve sobre el libro.

## Trama

Opcional: resumen completo con spoilers. En la web sale plegado.

## Trasfondo

Opcional: explicación del universo de ficción que el libro deja a medias. En la web sale plegado.
```

Otros campos opcionales: `serie`, `releido: true` y `escrito_etiqueta` (por ejemplo `s. VIII a. C.`).

## Añadir un texto al cuaderno

Los libros van al mapa, aunque sean de ensayo o de política. Los artículos, los números de revista, los folletos y los textos cortos van al cuaderno, una sección aparte de la web con su propia lista y un filtro por temas.

Crea `cuaderno/nombre-del-texto.md` (minúsculas, sin tildes, con guiones; no puede llamarse igual que un libro):

```markdown
---
titulo: Título del artículo
autor: Nombre del autor     # opcional
fuente: Nombre de la revista  # revista, periódico, web, folleto…
numero: n.º 12              # opcional
publicado: 2026-10          # opcional: año, año-mes o año-mes-día
leido: 2026-11              # año o año-mes
temas: [vivienda, trabajo]  # etiquetas libres, opcional
enlace: https://…           # opcional, al texto original
conexiones:                 # opcional
- libro: el-manifiesto-comunista
  texto: Por qué se relacionan.
- cuaderno: otro-texto-del-cuaderno
  texto: Por qué se relacionan.
---

## Notas

Lo que quiero recordar, con mis palabras. Admite párrafos, listas con `-` o `1.` y subtítulos con `###`.

## Resumen

Resumen del argumento, escrito por Claude.
```

El esquema, si lo hay, va en `datos/esquemas.yml` con el mismo nombre que el archivo. Las conexiones con libros aparecen también en la ficha del libro.

## Probarlo en el ordenador

```
pip install pyyaml
python scripts/construir.py
```

La web queda en `_site/index.html`.

## Créditos

Las reseñas y las notas son mías. Las notas de contexto y los esquemas los ha escrito Claude, una IA. Las portadas vienen de [Open Library](https://openlibrary.org).
