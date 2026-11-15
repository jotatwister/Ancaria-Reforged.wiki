**Castellano** · [English](Troubleshooting)

# Problemas frecuentes

## El mod no hace nada

- Comprueba que `ddraw.dll` está en la misma carpeta que `Sacred.exe` y que no hay otro arreglo de `ddraw.dll`.
- Solo funciona con **Sacred Gold 2.0.2.28 en inglés** (Steam o GOG). Con otra versión, el juego arranca normal.
- Pon `Log=1` en `SacredFix.ini` y mira en `SacredFix.log` si dice «Versión reconocida».

## Pantalla negra, cierre al arrancar o gráficos raros

1. Prueba `Renderer=d3d9` en `SacredFix.ini`.
2. Actualiza el controlador de tu tarjeta gráfica.
3. Prueba `D3D9Window=window` para descartar problemas con el modo de pantalla.

## Se cuelga al saltar los vídeos de inicio

Se ha visto alguna vez y no se ha podido reproducir. Si te pasa, pon `D3D9Videos=0` para saltarlos.

## Líneas finas en el escenario

Con antialiasing, entre las piezas del escenario 2D pueden verse juntas finas. `CloseGaps2D=0.5` (valor por defecto)
las tapa; si aún ves alguna, prueba 0.75, o baja el antialiasing.

## Bajones de FPS

- En ciudades con el zoom alejado: sube la *Caché de objetos* en el menú de opciones.
- En equipos modestos: baja el antialiasing y pon *Resolución interna = Juego*.

## No encuentro el menú de opciones

Desde la 0.9.1 se abre con la opción **«Ancaria Reforged»** del menú principal o del menú de Escape (ya no con F10).
Si quieres una tecla, ponla en la pestaña *Teclas* o en `[Menu] Key` (de F1 a F12). Si esas opciones no salen,
comprueba `EscButton=1` y `MainButton=1` en `[Menu]`.

## Los textos no caben o se ven raros

Si has cambiado la letra o su tamaño, vuelve a `Text=juego`, `Title=juego` y `Size=11` en `[Fonts]` (o desde el menú)
y reinicia el juego.

## Se ve borroso

Activa *Escalado de Windows* y *Resolución interna = Pantalla* (se aplican al reiniciar).

## Versión de GOG

Debería funcionar, porque es la misma compilación del juego que la de Steam, pero aún no se ha probado. Si la tienes,
cuéntanos cómo va abriendo una *issue*.

## Informar de un fallo

1. En `SacredFix.ini`, pon `Log=1` y, si el juego se cierra solo, también `CrashLog=1`.
2. Repite el fallo.
3. Abre una [issue](https://github.com/jotatwister/Ancaria-Reforged/issues) con: qué hiciste, qué pasó, tu
   `SacredFix.log`, tu tarjeta gráfica, tu monitor (resolución y Hz), tu versión de Windows y si es Steam o GOG.
   Una captura ayuda mucho.
