**Castellano** · [English](Changelog)

# Versiones

## 0.9.6 (beta)

**Arreglos**
- **Los vídeos ya no salen en negro:** el mod los reproduce con su propio reproductor (Media Foundation) en lugar del
  del juego (DirectShow), que en muchos equipos dejaba la pantalla en negro o el vídeo de inicio encima de la barra de
  carga (`[Display] VideoPlayer`).
- **Diario y artes sin juntas ni marcos:** las juntas en cruz del pergamino del diario, los marcos alrededor de los
  iconos de las artes y algunas rayitas ya no salen, con cualquier configuración (con o sin antialiasing, con cualquier
  resolución).
- **Menos cierres:** cierres al azar dentro del controlador gráfico; el juego usa el motor desde varios hilos a la vez
  y ahora se ordenan.
- **Marcador de la brújula en el mapa grande:** al pulsar la chincheta ya no salen botones repetidos ni una vista negra,
  y se puede poner el marcador.

**Novedades**
- **Misión seguida resaltada** en la lista de misiones: sale justo después de las principales, con un fondo dorado.

## 0.9.5 (beta)

**Arreglos**
- **Los textos del juego en tu idioma vuelven a funcionar:** la descarga de la 0.9.4 se compiló sin una parte del mod
  y el juego se quedaba en inglés.

**Novedades**
- **Contador de pociones** sobre cada botón de poción de la barra (`[Hud] PotionCount`).
- **Efectos de pociones en la barra de buffos:** poción del mentor y de muerte de no muertos, con su icono y su tiempo.

## 0.9.4 (beta)

**Arreglos**
- **Cierre con el zoom alejado junto a mucha agua** (puente de Silver Creek, costas) con el panorámico: la lista de
  baldosas de agua visibles del juego solo tenía sitio para 1750 y nunca se comprobaba. Ahora tiene muchas más y un tope
  (`WaterTiles`, `WaterTilesMax`). Probado en 16:9 y 21:9.

## 0.9.3 (beta)

**Arreglos**
- **Montar a caballo con el panorámico:** antes la imagen parpadeaba y el héroe se quedaba al lado del caballo. El juego
  vuelve a calcular con su proyección original y solo la imagen se dibuja en panorámico (16:9, 16:10 y 21:9; Direct3D 11 y 9).
- **El cursor sigue al enemigo también con armas a distancia**, también entre disparo y disparo; si mueves el ratón, deja de seguirlo.

## 0.9.2 (beta)

**Novedades**
- **Textos del juego en otro idioma:** con el `global.res` de otra versión del juego (o de un *language pack*) en
  `scripts\<código>\global.res`. La versión de Steam/GOG llevaba el inglés dentro y no hacía caso a otros idiomas.
- **Voces en otro idioma:** con el `sound.pak` de otra versión en `pak\<código>\sound.pak`, sin tocar el original.
- **Letras nítidas:** las letras del juego se pintan a la resolución de la pantalla en lugar de estirarse.
- **Arreglado:** rayitas sueltas junto a las letras y bajadas de FPS con fuentes de símbolos muy anchos (como la del checo).
- «Level», «Survival Bonus» y «Current» usan los textos del juego, así que siguen su idioma.

## 0.9.1 (beta)

**Novedades**
- **Comparar objetos:** junto a la ficha de un objeto, la del que llevas equipado en ese hueco, marcada «Equipado».
- **Oro al pasar:** se recoge solo, sin agacharse ni hacer clic (solo partida individual).
- **Cursor sobre el enemigo** atacado mientras te acercas (con *seguir al enemigo* del juego).
- **Opción «Ancaria Reforged» en el menú principal y en el de Escape.** F10 queda libre (se puede poner una tecla).
- **Letra a elegir** para textos y títulos del juego y del mod, con tamaño de 8 a 14.
- **Ultrapanorámico 21:9:** el ancho «Monitor» llega a 1840 y es el valor por defecto; arreglada la hierba lisa en los
  lados de las pantallas anchas.
- **Pantalla completa exclusiva con Direct3D 9:** ya no se cierra al arrancar; usa la resolución del monitor.
- El minimapa y las misiones se ocultan con el inventario, el comerciante u otra ventana de la izquierda abiertos.

## 0.9.0 (beta) — primera versión pública

**Motor e imagen**
- Motor Direct3D 11 propio, con Direct3D 9 de reserva; modos sin bordes, ventana y pantalla completa.
- Panorámico 1366×768 (o según el monitor), con la interfaz centrada y los menús a pantalla completa.
- Dibujo a la resolución del monitor, antialiasing, filtrado anisótropo, luz por píxel, enfoque y ajuste de color.

**Arreglos**
- Cuelgue al arrancar con la ventana en negro, color de 16 bits en Windows modernos, falta del modo de vídeo,
  cierres con Alt+Tab y con los vídeos.
- Bajones de FPS en ciudades con el zoom alejado.
- La ventana ya no se minimiza ni se queda en negro al cambiar de programa.
- Ratón exacto con bandas negras y al moverse la cámara.
- Líneas finas entre piezas del escenario con antialiasing.

**Interfaz**
- Minimapa siempre visible, buffos activos con su tiempo, nivel y bonus de supervivencia, misiones activas.
- Nombres del botín fijos con Alt y filtro por calidad.
- Autocast, segundos de recarga y teclas reasignables.
- Menú F10 con el estilo del libro del juego, en castellano o inglés, con explicación de cada opción.

**Compatibilidad**
- Steam y GOG (la de GOG, misma compilación, aún sin probar).
