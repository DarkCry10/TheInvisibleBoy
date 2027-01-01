# Recursos visuales de I.B.

Esta carpeta contiene las imágenes publicadas del archivo de personaje The Invisible Boy.

## Estructura actual

```
assets/
└── ib/
    ├── ib-page-01.webp … ib-page-43.webp   42 ilustraciones en tamaño completo (la página 36 duplica la 35)
    ├── manifest.json                        página, archivo, dimensiones, peso y formato de origen
    └── thumbs/
        └── ib-page-NN.webp                  miniaturas para la cuadrícula (lado mayor ≈ 600 px, WebP calidad 75)
```

La galería de `index.html` muestra las miniaturas de `assets/ib/thumbs/` con carga diferida y abre la imagen completa de `assets/ib/` solo en el lightbox. El antiguo paquete `TheInvisibleBoy_42_imagenes_WebP.zip`, que contenía exactamente estos mismos archivos, se retiró porque ya no se usa.

## Reglas

- Conservar cada imagen original sin sobrescribirla.
- Publicar derivados WebP optimizados para la web.
- Mantener nombres de archivo descriptivos y estables.
- Registrar en el inventario la etapa narrativa, el tipo de lámina y la procedencia.
- No publicar páginas completas de documentos administrativos ni imágenes que contengan datos personales.
- No confundir láminas de referencia, ilustraciones narrativas y arte final; cada una tiene una función documental distinta.
