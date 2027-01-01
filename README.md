# The Invisible Boy — DarkCry 1.0

Archivo independiente de personaje para **Invisible Boy From DarkCry (I.B.)**.

Sitio publicado: https://darkcry10.github.io/TheInvisibleBoy/

## Estado

- Archivo editorial y visual publicado: versión 0.2.
- Página en español.
- Indexación habilitada: la página declara `index, follow, max-image-preview:large` y `robots.txt` permite el rastreo.
- Galería visual extendida con 42 imágenes WebP, guardadas como archivos individuales en `assets/ib/` (una por lámina, `ib-page-NN.webp`). Se muestran después de la información biográfica, narrativa y discográfica; cada lámina conserva su título y descripción, ofrece ampliación en lightbox y no requiere abrir Dropbox.
- La cuadrícula carga miniaturas WebP de unos 600 px de lado mayor (`assets/ib/thumbs/`) con carga diferida (`loading="lazy"`), `width`/`height` y texto alternativo. La imagen completa solo se descarga al abrir el lightbox. La galería ya no depende de un ZIP ni de bibliotecas externas.

## Criterio editorial

1. I.B. es el sujeto basal / Kernel de DarkCry 1.0; no se presenta como un integrante más de una banda.
2. Violet, Dolly y DCX se describen como respuestas narrativas y vocales distintas vinculadas al mismo origen.
3. La edad visual canónica de I.B. se mantiene en 16 años. Las etapas adultas y las rutas Z se identifican por separado.
4. La cronología principal, las transmutaciones y las líneas alternativas no se mezclan como si fueran una sola continuidad lineal.
5. El reparto vocal de cada canción se conserva según la ficha técnica de su obra.
6. No se publican letras completas ni materiales que el autor mantiene reservados.
7. La página muestra el número de inscripción DDI 2026-A-14348 como número asignado. El certificado formal se añadirá solo después de recibirlo y revisar qué datos deben ocultarse.
8. Nunca se publican RUT, comprobantes de pago, datos bancarios, códigos de solicitud ni documentos administrativos completos.
9. Las vistas previas de Dropbox son enlaces externos; si una URL de vista previa cambia, se actualizará desde el archivo fuente.

## Fuentes de trabajo

- Biblia Oficial - I.B. From DarkCry.docx
- Biblia I.B. Completa.pdf
- Biblia imagenes I.B..pdf
- Biblia de personaje I.B.pdf
- The Invisible Boy Album.docx
- CT The Invisible Boy 2.0 (The Dark Side of the Moon).docx
- The Invisible Boy 2.0, The dark side of the moon.docx
- Documentos de los cuatro Pilares, sub-eras, diarios y líneas alternativas.
- Carpeta de imágenes de I.B. en Dropbox: 13 archivos JPG de referencia, retratos, escenas, poses y estudios de objetos.

Los documentos fuente permanecen en Dropbox. Este repositorio contiene únicamente el material editorial seleccionado para publicación.

## Estructura

- `index.html`: contenido editorial, galería local de 42 imágenes WebP, lightbox y biblioteca de portadas.
- `styles.css`: sistema visual responsive y galería.
- `script.js`: menú móvil.
- `assets/ib/`: las 42 ilustraciones WebP en tamaño completo (`ib-page-01.webp` … `ib-page-43.webp`; la página 36 es duplicado de la 35 y no tiene archivo propio) y `manifest.json` con página, dimensiones, peso y formato de origen.
- `assets/ib/thumbs/`: miniaturas WebP (lado mayor ≈ 600 px, calidad 75) usadas por la cuadrícula.
- `assets/README.md`: inventario y reglas de los recursos visuales.
- `SOURCES.md`: índice de fuentes editoriales.

## Siguiente etapa

1. Verificar nombres y descripciones de las imágenes con la Biblia visual.
2. Verificar cronología, créditos y asignación vocal con las fuentes.
3. Revisar el certificado DDI formal y actualizar el bloque documental.
