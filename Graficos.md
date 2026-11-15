**Castellano** · [English](Graphics)

# Gráficos

## Motor

- **Direct3D 11** (por defecto): el motor propio del mod. Si tu equipo no puede iniciarlo, el mod pasa solo a
  Direct3D 9.
- **Direct3D 9:** alternativa por si Direct3D 11 te da problemas. Tiene menos opciones de calidad.

## Modos de pantalla

| Modo | Para qué |
|---|---|
| **Sin bordes** (recomendado) | Ventana a pantalla completa: cambias de programa al instante y no se minimiza. |
| Ventana | Con marco, del tamaño que quieras. |
| Completa | Pantalla exclusiva, a la resolución de tu monitor. Se minimiza al cambiar de programa y vuelve sola. |

## Resolución y panorámico

El juego se ve a **1366×768** (más mundo a los lados que los 1024×768 originales) y la interfaz se mantiene centrada
en su tamaño original. Con *Ancho del juego = Monitor* se ajusta a la forma de tu pantalla: 16:9 → 1366,
16:10 → 1229, 4:3 → 1024 y **21:9 → hasta 1840** (es el valor por defecto). Las pantallas 32:9 (doble ancho) se
quedan en 1840 con bandas.

**Resolución interna = Pantalla** dibuja a la resolución de tu monitor (1080p, 1440p, 4K): **la misma vista, más
nítida**. *Juego* dibuja a 1366×768 y la estira; *1,5x* y *2x* son aún más nítidos pero cuestan más.

## Calidad

- **Antialiasing:** suaviza los bordes, también los de la interfaz y el escenario 2D.
- **Filtrado anisótropo:** texturas nítidas en ángulo; casi gratis.
- **Luz por píxel:** personajes con sombreado suave bajo antorchas y hechizos.
- **Enfoque y color:** ajustes de la imagen final, al gusto.

## Qué elegir según tu equipo

| Equipo | Recomendación |
|---|---|
| Portátil o tarjeta integrada | Antialiasing No o 2x, Resolución interna *Juego*. |
| Equipo normal | Lo que viene por defecto (antialiasing 4x, resolución *Pantalla*). |
| Tarjeta potente | Antialiasing 8x; *1,5x* o *2x* si te sobra. |
| Monitor de 120/144 Hz | Límite de FPS a 60 si prefieres el ritmo del juego original. |

Si ves bajones en las ciudades con el zoom alejado, sube la *Caché de objetos*.
