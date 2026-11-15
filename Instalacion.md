**Castellano** · [English](Installation)

# Instalación

## Requisitos

- **Sacred Gold, versión 2.0.2.28 en inglés**, de Steam o de GOG (la de GOG aún sin probar). Otras versiones
  o idiomas del ejecutable no se reconocen: el mod no hace nada y el juego arranca como siempre.
- **Windows 10 u 11** y una tarjeta gráfica con **DirectX 11**.

## Instalar

1. Descarga el mod de [GitHub](https://github.com/jotatwister/Ancaria-Reforged/releases) (`Ancaria-Reforged-X.Y.Z.zip`) o de [Nexus Mods](https://www.nexusmods.com/sacred/mods/77).
2. Abre la carpeta del juego, donde está `Sacred.exe`:
   - **Steam:** clic derecho en Sacred Gold → *Administrar* → *Ver archivos locales*.
   - **GOG Galaxy:** clic en el juego → *Administrar instalación* → *Mostrar carpeta*.
3. Copia ahí **`ddraw.dll`** y **`SacredFix.ini`**.
4. Arranca el juego. Las opciones están en **«Ancaria Reforged»**, en el menú principal y en el menú de Escape.

> Si tenías otro `ddraw.dll` de otro arreglo (por ejemplo dgVoodoo o cnc-ddraw), quítalo: solo puede haber uno.

## Actualizar

Sustituye **solo `ddraw.dll`**. Conserva tu `SacredFix.ini`: las opciones nuevas que no estén en él usan su valor por
defecto, y se pueden cambiar desde el menú de opciones. Con un `SacredFix.ini` de la 0.9.0, F10 sigue abriendo el
menú; para dejarlo libre, borra la tecla en la pestaña *Teclas* (Supr).

## Desinstalar

Borra `ddraw.dll`. Si quieres quitarlo todo, borra también lo que crea el mod en la carpeta del juego:

| Archivo o carpeta | Qué es |
|---|---|
| `SacredFix.ini` | La configuración |
| `SacredFix.ini.original` | Copia del `SacredFix.ini` antes del primer cambio desde el menú |
| `SacredFix.log` | El registro (solo si lo has activado) |
| `SacredFix_cache`, `SacredFix_shaders` | Cachés para que el menú y los gráficos carguen más rápido |

El mod no modifica `Sacred.exe` ni `Settings.cfg`, ni tus partidas guardadas.
