**Castellano** · [English](Configuration-file)

# Archivo de configuración (SacredFix.ini)

`SacredFix.ini` va junto a `Sacred.exe`. Casi todo se cambia desde el [Menú de opciones](Menu-de-opciones); el archivo sirve para
lo demás. Si falta una línea, se usa su valor por defecto. 1 = activado, 0 = desactivado. Al cambiar algo desde el
menú por primera vez se guarda una copia, `SacredFix.ini.original`.

## [General]

| Clave | Por defecto | Qué hace |
|---|---|---|
| `Enabled` | 1 | 0 = el mod no aplica nada (solo reenvía las llamadas gráficas). |
| `Log` | 0 | 1 = escribe `SacredFix.log` (útil para informar de un fallo). |

## [Fixes]

| Clave | Por defecto | Qué hace |
|---|---|---|
| `Force32Bit` | 1 | Color de 32 bits siempre (el de 16 bits se cuelga en Windows 8 y posteriores). |
| `VideoModeFallback` | 1 | Si falta el modo de vídeo pedido, usa el más parecido en vez de cerrarse. |
| `FocusFix` | 1 | Evita el cuelgue al arrancar si Windows no deja la ventana en primer plano. |
| `Widescreen` | 1 | Resolución panorámica. |
| `ObjectCache` / `ObjectCacheSize` | 1 / 16384 | Caché de objetos más grande (el juego traía 4096). |
| `LayeredTiles` / `LayeredTilesMax` | 1 / 16384 | Más baldosas con hierba y detalles por fotograma (el juego traía 1750): sin hierba lisa en los lados con pantallas anchas. |
| `WaterTiles` / `WaterTilesMax` | 1 / 16384 | Más baldosas de agua por fotograma y con tope (el juego traía 1750 sin comprobar): sin cierres con el zoom alejado junto a mucha agua. |
| `TrackEnemy` / `TrackEnemyLift` | 1 / 40 | El cursor se queda sobre el enemigo atacado (con *seguir al enemigo* del juego) y altura sobre sus pies. |
| `GameFonts` | 1 | Letra y tamaño de los textos del juego (ver `[Fonts]`). |

## [Display]

| Clave | Por defecto | Qué hace |
|---|---|---|
| `Renderer` | d3d11 | d3d11, d3d9 o ddraw (el DirectDraw de Windows, sin mejoras). |
| `D3D9Window` | borderless | borderless, window o fullscreen. |
| `MultiSample` | 4 | Antialiasing: 0, 2, 4 u 8. |
| `RenderScale` | auto | auto (resolución de la pantalla), 1 (la del juego), 1.5, 2… |
| `KeepAspect` | 1 | Bandas negras para conservar la proporción; 0 = estirar. |
| `DpiAware` | 1 | Compatible con el escalado de Windows. |
| `MaxFps` | 0 | Límite de FPS; 0 = el del monitor. |
| `Anisotropy` | 16 | Filtrado anisótropo: 0, 2, 4, 8 o 16. |
| `AlphaToCoverage` | 1 | Bordes suaves en pelo y hojas (con antialiasing). |
| `Sharpen` | 0.4 | Enfoque, de 0 a 1. |
| `FontSharp` | 1 | Letras del juego nítidas a la resolución de la pantalla (con d3d11): 0 = como antes, 1 = máximo. |
| `PixelLighting` | 1 | Luz por píxel en lo 3D. |
| `Gamma` / `Contrast` / `Brightness` / `Saturation` | 1 / 1 / 0 / 1 | Ajuste de color. |
| `CloseGaps2D` | 0.5 | Con antialiasing, tapa juntas finas entre piezas del escenario 2D. |
| `D3D9Videos` | 1 | 0 = se saltan los vídeos de inicio y las cinemáticas. |
| `VideoPlayer` | 1 | 1 = el mod reproduce los vídeos (Media Foundation); 0 = los reproduce el juego (DirectShow). |
| `Width` / `Height` | auto / 768 | Tamaño de la imagen del juego; `auto` según el monitor (hasta 1840 en 21:9). |
| `UiCenter`, `MenuBackground`, `PortraitsRight` | 1 | Interfaz centrada, fondos de menú a pantalla completa y retratos a la derecha. |
| `Groups` | — | Partes del parche panorámico. No cambiar. |

## [Menu]

`Enabled` (1), `Key` (vacía = sin tecla; F1 a F12), `Language` (es o en), `EscButton` (1, opción en el menú de Escape)
y `MainButton` (1, opción en el menú principal).

## [Fonts]

| Clave | Por defecto | Qué hace |
|---|---|---|
| `Text` | juego | Letra de los textos: `juego` (AntiquaSSK) o el nombre de una fuente instalada o de la carpeta `font`. |
| `Title` | juego | Letra de títulos, botones y menús: `juego` (Carolingia) o el nombre de una fuente. |
| `Size` | 11 | Tamaño de todas las letras del juego, de 8 a 14 (11 = original). |

## [Language]

| Clave | Por defecto | Qué hace |
|---|---|---|
| `Game` | juego | Idioma de los textos del juego: `juego` o un código (SP, DE, FR, IT, PL, HU, RU, CZ…) con su `scripts\<código>\global.res`. |
| `Voices` | juego | Idioma de las voces: `juego` o un código con su `pak\<código>\sound.pak`. |

## [Fps], [MiniMap], [Buffs]

Activación, posición, tamaño y aspecto del contador de FPS, el minimapa y los buffos. En `[Buffs]`, `Show`, `Hide` y
`Permanent` aceptan números de artes (1000 en adelante) o de hechizos (1 a 72) para forzar, ocultar o mostrar sin
tiempo un buff concreto.

## [Keys]

| Clave | Por defecto | Qué hace |
|---|---|---|
| `QuickCast` | 1 | Autocast con las teclas 6 a 0. |
| `HoldMs` / `CastDelayMs` | 350 / 80 | Tiempos del autocast (milisegundos). |
| `CooldownSeconds` | 1 | Segundos de recarga sobre la barra. |
| `Remap` | vacío | Teclas traducidas «de:a», p. ej. `1:6,2:7,F1:1`. Mejor desde el menú. |

## [Items] y [Hud]

`AltToggle` (1), `MinQuality` (0 a 3), `Compare` (1, comparar con lo equipado), `AutoGold` (1, oro al pasar),
`HeroInfo` (1), `PotionCount` (1, pociones que quedan sobre sus botones) y `Quests` (1). Ver [Funciones](Funciones).

## [Debug]

Herramientas de diagnóstico. Para jugar, todo a 0. `CrashLog=1` añade al registro los fallos graves: úsalo junto a
`Log=1` si el juego se cierra solo.
