**Castellano** · [English](Features)

# Funciones

Todas se activan, desactivan y ajustan en el [Menú de opciones](Menu-de-opciones).

## Minimapa

Un minimapa redondo siempre visible en la esquina superior izquierda, con su propio zoom. El mapa del tabulador
sigue funcionando como siempre. Se oculta en escenas cinemáticas, con ventanas que tapan el mundo y con el inventario,
el comerciante u otra ventana de la izquierda abiertos (igual que la lista de misiones).

## Buffos activos

Junto al retrato del héroe aparecen los iconos de los efectos activos (refuerzos, auras y transformaciones) con un
velo que muestra el tiempo que les queda. Solo salen las artes y hechizos que tienen duración en el juego; el tiempo
corre solo mientras juegas, no en pausa. Las invocaciones no se muestran, porque el juego no indica cuándo mueren.

## Pociones

Sobre cada botón de poción de la barra sale cuántas te quedan de ese tipo en el inventario; si no queda ninguna, no
sale nada. La poción del mentor y la de muerte de no muertos aparecen además en la barra de buffos, con su icono y el
tiempo que les queda.

## Nivel y bonus de supervivencia

A la izquierda del retrato se ven el **nivel** del héroe y su **bonus de supervivencia**, calculados igual que en la
ficha del personaje, sin tener que abrirla.

## Misiones activas

Debajo del minimapa, el **título y el objetivo actual** de cada misión en curso: las principales en dorado y las
secundarias en azul. La que sigue la brújula (la que marcas en el diario) sale justo después de las principales,
con un fondo dorado. Las completadas y fallidas no salen. Los textos son los del juego, en su idioma.

## Nombres del botín con Alt

- **Un toque corto de Alt** deja los nombres de los objetos del suelo **fijos**, y se pueden pinchar para cogerlos.
  Otro toque los quita.
- **Mantener Alt** invierte el modo mientras la mantienes: sin nombres fijos los muestra, y con nombres fijos los oculta.
- **Filtro por calidad:** con los nombres fijos, elige qué se ve: todo, desde azules (mágicos), desde amarillos
  (raros) o solo verdes y dorados (set y únicos). El oro se ve siempre.
- Alt+Tab, Alt+F4 o Alt+clic no cuentan como toque.

## Comparar objetos

Al pasar el ratón por un objeto (mochila, cofre, comerciante, herrero, intercambio…), junto a su ficha aparece la del
objeto que llevas **equipado** en ese hueco, hecha por el propio juego y marcada con «Equipado» en dorado. Con anillos o
armas salen las dos equipadas. Si no llevas nada en ese hueco, o el objeto ya está equipado, no sale nada.

## Recoger el oro al pasar

El oro se recoge solo al pasar a su lado, sin agacharse ni hacer clic. El resto de objetos se recoge como siempre.
Solo en partida individual: en red el juego no lo permite.

## El cursor sobre el enemigo

Con la opción del juego *seguir al enemigo* activada, al atacar a un enemigo el cursor se queda sobre él mientras te
acercas, aunque se mueva (el juego original solo compensaba la cámara y el cursor se quedaba atrás).

## Letra y tamaño

En la pestaña *Juego* se elige el tipo de letra de los textos y de los títulos (cualquiera instalada en Windows, o un
`.ttf`/`.otf` copiado en la carpeta `font` del juego) y su tamaño, de 8 a 14 (11 es el original). Cambia todos los
textos del juego y los del mod. Se aplica al reiniciar. Con tamaños grandes, algún texto puede no caber en su recuadro.

## Idioma de los textos y de las voces

La versión de Steam/GOG solo trae el inglés. Con los archivos de otra versión del juego (o de un *language pack*):
- **Textos:** copia su `global.res` en `scripts\<código>\global.res` (SP castellano, DE alemán, FR, IT, PL, HU, RU, CZ…).
- **Voces:** copia su `sound.pak` en `pak\<código>\sound.pak`, sin sustituir el original.

Luego elige *Idioma del juego* y *Voces del juego* en la pestaña *Juego* y reinicia. Se pueden mezclar (por ejemplo,
textos en checo con voces en inglés). El mod no incluye ningún archivo del juego. Las fuentes del juego no tienen todas
las letras de algunos idiomas (ě, č, ř…): Windows pone otra parecida; si prefieres, elige una en *Letra del texto*.

## Autocast

Las teclas de las artes de combate (**6 a 0**) lanzan el arte al momento hacia el cursor, sin tener que seleccionarlo
y pulsar el botón derecho. No actúa con el chat abierto.

## Segundos de recarga

Sobre cada arte de la barra en recarga aparecen los segundos que faltan. Quedan por debajo de las ayudas del juego y
del cursor.

## Teclas

En la pestaña *Teclas* del menú se reasignan los atajos de la partida sin conexión, y también la tecla del menú.
Por ejemplo, para tener las artes en 1 a 5 y las armas en F1 a F5. El cambio se aplica al momento. El menú no tiene
tecla por defecto (se abre desde los menús del juego), pero se le puede poner una.

## Ventana y Alt+Tab

En los modos *Sin bordes* y *Ventana*, el juego ya **no se minimiza** al cambiar de programa: se queda visible con la
última imagen, en pausa como siempre.
