# E5 · Editor de fotos

Alfonso Bercedo Núñez · DAM2 · PMDM · UD3 · Sesión 5 (18/12/2026)

Paquete `es.prometeo.pmdm.ud3.e5`. Logcat: `tag:E5`. Al abrir, se carga la imagen de ejemplo `paisaje.jpg` (3000×2000) de `res/drawable-nodpi`.

## Niveles completados

| Nivel | Qué hace | Hecho |
|---|---|---|
| Nivel 1 (5) | Botón «Elegir foto» con el selector del sistema (`PickVisualMedia` + `ImageOnly.INSTANCE`, sin permisos). Carga reducida en dos pasadas (`inJustDecodeBounds` + `inSampleSize`) para que el lado mayor quede por debajo de 1080 px; el `inSampleSize` sale en Logcat y en pantalla. Interruptor «Escala de grises» | ✅ |
| Nivel 2 (3) | `SeekBar` de brillo (−100…100) y contraste (0,5…2,0) que actualizan la imagen con una sola `ColorMatrix`. Botón «Rotar 90°» con `Matrix.postRotate(90f)` | ✅ |
| Reto (2) | Barra de calidad 5–100 y botón Comparar que muestra KB y ms de JPEG, PNG y WebP. Botón Guardar que, en Android 10+, guarda la imagen editada en la galería (`Pictures/UD3`) con `MediaStore` | ✅ |

## Capturas del emulador

| Nivel 1 · selector del sistema | Nivel 1 · foto 4000×3000 cargada con inSampleSize=4 | Nivel 1 · escala de grises |
|---|---|---|
| ![Selector](captura_selector.png) | ![Captura de E5](captura.png) | ![Gris](captura_gris.png) |

| Nivel 2 · brillo, contraste y rotada | Reto · comparativa a calidad 75 | Reto · guardada en Pictures/UD3 |
|---|---|---|
| ![Ajustes](captura_ajustes.png) | ![Comparar](captura_comparar.png) | ![Guardado](captura_guardado.png) |

## Carga reducida (Logcat)

```
Original 3000x2000 › inSampleSize=4 › cargada 750x500 (1464 KB en memoria)     ← imagen de ejemplo al abrir
Foto elegida: content://media/picker/0/com.android.providers.media.photopicker/media/37
Original 4000x3000 › inSampleSize=4 › cargada 1000x750 (2929 KB en memoria)    ← foto elegida en el selector
```

Con `inSampleSize=2` quedaría 1500×1000, que pasa de 1080. Por eso se duplica hasta 4. Cargada entera, la foto ocuparía 3000 × 2000 × 4 B = 24 MB en memoria; reducida ocupa unos 1,4 MB.

## Tabla de tamaños

Medidos en el emulador (Pixel 6, API 37) con el botón Comparar sobre una foto de 4000×3000 cargada a 1000×750, sin filtros (Logcat `tag:E5`):

| Formato | Calidad 25 | Calidad 75 | Calidad 100 | Tiempo (calidad 75) |
|---|---|---|---|---|
| JPEG | 8 KB | 19 KB | 275 KB | 4 ms |
| PNG | 497 KB | 497 KB | 497 KB | 191 ms |
| WebP (lossy) | 5 KB | 7 KB | 97 KB | 43 ms |

- **PNG** da siempre 497 KB: es sin pérdida e ignora la calidad. Además es el más lento (≈190 ms).
- **WebP** es el que menos ocupa a cualquier calidad (a 75, unas 2,7 veces menos que JPEG), pero tarda unas 10 veces más en comprimir.
- **JPEG** es el más rápido (4–21 ms). De 75 a 100 su tamaño se multiplica por 14 sin que la diferencia se note a simple vista.

La foto guardada con Guardar (JPEG a calidad 100) aparece en `/sdcard/Pictures/UD3/UD3_20261218_120547.jpg` (282 549 B).

## ¿Qué formato para una galería y cuál para un icono con transparencia?

- **Galería de fotos → WebP con pérdida (o JPEG).** Las fotos tienen muchos colores y degradados. Un formato con pérdida las reduce mucho sin que se note a calidad 75–85. WebP ocupa menos que JPEG a la misma calidad visual. JPEG es la opción más compatible si las fotos salen de la app.
- **Icono con transparencia → PNG (o WebP sin pérdida).** JPEG no tiene canal alfa, así que la transparencia se perdería. Además, un icono tiene bordes nítidos y pocos colores, y un formato sin pérdida no mete artefactos alrededor de los bordes. PNG lo admite todo; WebP sin pérdida también y suele ocupar menos.

## Cómo funciona

- **Filtros:** una matriz de 4×5 en la que cada fila calcula un canal. Con `c` = contraste y `b` = brillo, cada canal es `c·valor + t`, con `t = (1 − c)·128 + b`. Así el contraste se centra en el gris medio (128) y el brillo suma o resta. Para el gris se concatena `setSaturation(0)` con `postConcat`. La matriz se aplica con un `Paint` + `ColorMatrixColorFilter` al dibujar la base en un `Bitmap` nuevo. Así la imagen procesada se puede comparar y guardar.
- **Rotar:** `Bitmap.createBitmap(origen, 0, 0, w, h, matriz, true)` con `postRotate(90f)`. La rotación se guarda en la base, y los filtros se aplican después.
- **Comparar:** `compress()` en un `ByteArrayOutputStream`, midiendo con `System.nanoTime()`. WebP usa `WEBP_LOSSY` en Android 11+ y `WEBP` en versiones anteriores.
- **Guardar:** `insert` en `MediaStore.Images` con `RELATIVE_PATH = Pictures/UD3` e `IS_PENDING = 1`, se escribe el JPEG y se pone `IS_PENDING = 0` para que aparezca en la galería. No necesita permisos en Android 10+.
- **Girar la pantalla:** se guardan la URI de la foto y las rotaciones. Las barras y el interruptor conservan su valor solos.
