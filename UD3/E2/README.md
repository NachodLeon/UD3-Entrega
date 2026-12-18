# E2 · Lista de reproducción

Alfonso Bercedo Núñez · DAM2 · PMDM · UD3 · Sesión 2 (04/12/2026)

Proyecto de partida: P2_Reproductor. Paquete `es.prometeo.pmdm.ud3.e2`. Logcat: `tag:E2`.

## Niveles completados

| Nivel | Qué hace | Hecho |
|---|---|---|
| Nivel 1 (5) | La `SeekBar` avanza con un `Handler` cada 200 ms y, si la mueves con el dedo (`fromUser`), la música salta a ese punto. Debajo se ve el tiempo `0:12 / 0:20` | ✅ |
| Nivel 2 (3) | Lista de objetos `Pista` (título + `resId`), botones Anterior/Siguiente circulares, texto «2/4 · Título» y paso automático a la siguiente en `onCompletion` | ✅ |
| Reto (2) | `pista_rota.mp3` está en la lista: al llegar a ella sale un aviso y se salta a la siguiente sin cerrar la app. El disco gira solo mientras suena, también tras saltar o pausar. Al girar la pantalla se conservan la pista, la posición y si estaba sonando (`onSaveInstanceState`) | ✅ |

## Capturas del emulador

| Nivel 1 y 2 · sonando «2/4 · Pista 2» | Reto · pista rota avisada y saltada | Reto · girada, misma pista y posición |
|---|---|---|
| ![Captura de E2](captura.png) | ![Aviso de pista rota](captura_pista_rota.png) | ![Pantalla girada](captura_girada.png) |

## ¿Qué pasa si `onError` devuelve `false`?

Devolver `true` significa «el error ya lo he gestionado yo». Si devuelve `false`, `MediaPlayer` considera que nadie lo ha gestionado y **llama al `OnCompletionListener`**, como si la pista hubiera terminado bien. Si no hay `OnCompletionListener`, no pasa nada más: el reproductor se queda en estado *Error* sin avisar.

En esta app, con `false` se ejecutaría mi `onCompletion`. Ese método marca COMPLETADO y pasa a la siguiente pista, pero sin mostrar el aviso de pista dañada y reproduciendo aunque estuviera en pausa. Por eso devuelvo `true` y hago el salto yo, con el aviso.

## Cómo funciona

- **Lista:** se guarda como `List<Pista>`. Con `(indice + 1) % tamaño` se avanza y con `(indice - 1 + tamaño) % tamaño` se retrocede, así la lista es circular.
- **Pista rota:** `prepareAsync()` falla y salta `onError`. Muestro un `Toast`, lo apunto en Logcat y llamo a `siguiente()`. Si fallara `setDataSource()` con `IOException`, se hace lo mismo. Un contador `erroresSeguidos` evita un bucle infinito si todas las pistas estuvieran rotas.
- **Disco:** `ObjectAnimator` sobre `View.ROTATION` con `LinearInterpolator` y repetición infinita. Se usa `start()`/`resume()` al reproducir y `pause()` al pausar, terminar o fallar. Al cambiar de pista se reinicia a 0°.
- **Girar la pantalla:** en `onSaveInstanceState` se guardan el índice, la posición y si sonaba. En `onCreate` se recuperan y la pista se prepara en ese mismo punto.

## Secuencia en Logcat al llegar a la pista rota

Paso automático de la pista 2 a la pista rota, aviso y salto a la pista 3:

```
D E2 : Estado › COMPLETADO
D E2 : Fin de «Pista 2 · Arpegio en Do» › paso a la siguiente
D E2 : Estado › INACTIVO
D E2 : Estado › PREPARANDO
E E2 : Error en «Pista rota · Archivo dañado»: what=1 extra=-2147483648
D E2 : Estado › ERROR
D E2 : Estado › INACTIVO
D E2 : Estado › PREPARANDO
D E2 : Estado › PREPARADO
D E2 : Estado › REPRODUCIENDO
```

`what=1` es `MEDIA_ERROR_UNKNOWN` y `extra=-2147483648` es `MEDIA_ERROR_SYSTEM`: el decodificador no reconoce el archivo. La app no se cierra y sigue sonando la pista 3.

## Secuencia en Logcat al girar la pantalla

```
D E2 : Estado › PAUSADO
D E2 : Guardo: pista 3 en 0:05 sonando=true
D E2 : Estado › INACTIVO
D E2 : Recupero tras girar: pista 3 en 0:05 sonando=true
D E2 : Estado › PREPARANDO
D E2 : Estado › PREPARADO
D E2 : Estado › REPRODUCIENDO
```

## Nota sobre el audio

P2_Reproductor solo trae `pista1.mp3` y `pista_rota.mp3`. He generado `pista2.mp3` (20 s) y `pista3.mp3` (18 s) para completar la lista de tres pistas buenas.
