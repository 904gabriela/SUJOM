# Estado del proyecto

Dónde está SUJOM, qué se ha hecho, qué falta y en qué orden.

Rama `claude/sujom-otome-game-uxw5ev`, que es la rama por defecto del
repositorio.

Complementa a los otros documentos, no los sustituye:

| Documento | Para qué |
|---|---|
| **`BIBLIA.md`** | El mundo. Manda sobre el guion. |
| **`SUJOM_HANDOFF.md`** | Arquitectura técnica, para un agente nuevo. |
| **`art-crudo/DECISIONES.md`** | Qué arte se aprobó y por qué. |
| **`art-crudo/ENCARGO-PERSONAJES.md`** | Lo que se le pasa a la artista. |
| **`art-crudo/ENCARGO-ALBUM.md`** | El plan de las 26 fotos. |
| **`ESTADO.md`** ← este | La foto de conjunto y el plan. |

La guía web «Volver a ASSIST» (24/12) queda como **referencia del
prototipo**. Algunas decisiones que presenta como confirmadas, como el
laboratorio y *heels*, están pendientes de verificar. Si no coincide con
estos documentos, mandan los documentos.

---

## 1. Qué es

**ASSIST: Connected Hearts.** Un juego otome que finge ser una app de
mensajería. Conoces a cuatro personajes, te escriben, te caen bien. Y
luego una foto se repite, una fecha no cuadra, y alguien no se acuerda
de algo que te contó.

Debajo: ASSIST observa a alguien en redes, espera a saber por dónde
entra, le anuncia SUJOM de forma dirigida para que descargarlo parezca
idea suya, y acaba conectando su conciencia a una máquina. Los cuatro
ya están dentro. Ellos creen que están chateando.

> **Simple en la superficie porque la inteligencia complicada está
> debajo.** Nunca se explica nada. El romance va primero; el misterio
> sale de dentro del romance.

---

## 2. Estado real, en números

| Área | Estado |
|---|---|
| **Motor** | Funcionando. ~10.500 líneas de JS, sin build ni dependencias. |
| **Guion** | Cuatro rutas completas (~1.000 líneas cada una) + común + secreta. **Contradice la biblia en cuatro sitios.** |
| **Stickers** | **40 de 40 en `assets/`**, pero ninguna conversación los usa todavía: el guion sólo manda tres emojis. |
| **Fotos de perfil** | **4 de 4 instaladas.** |
| **Retratos y expresiones** | Generados, en `assets/`. Provisionales. |
| **Álbum** | **13 bases de 23 y 1 gemela de 3 instaladas** (`ryu_ramen`, `kenta_cat`, `reiko_coffee`, `ryu_cross`, `lara_momo`, `kenta_ramen`, `lara_coffee`, `sys_chairs`, `lara_outfit`, `ryu_window`, `reiko_city`, `reiko_city` gemela, `reiko_office`, `ryu_lab`). El resto sigue dibujado por código. |
| **Comprobaciones** | Dos scripts. No hay suite ni CI. |
| **Pieles** | Una, `piel-noche.css`, cargada siempre. No hay selector. |

---

## 3. Lo que se ha hecho

### 3.1 El mundo

**`BIBLIA.md` se escribió de cero.** No existía: la premisa se había
hablado antes de los diseños, no se puso por escrito, y las fichas de
los cuatro personajes acabaron contando otra historia sin que nadie lo
notara. Ahora recoge el método de reclutamiento, por dónde entró cada
uno, qué pasa después, y el reparto según las hojas de diseño.

**El reparto puesto al día** en `data/characters.js` y en los tres
sitios donde las edades se dicen en voz alta: Ryu 26, Kenta 23, Lara
18, Reiko 25. Los colores de respaldo se muestrearon del arte pintado
en vez de inventarlos — **Lara era rubia de ojos verdes en el código y
es rosa**. Y el perro pasó a llamarse Sándwich.

**Lara entró con 17, no con 21.** El registro interno la hacía más
joven ahora que cuando entró. Corregido en `data/files.js`,
`data/browser.js` y `data/story/lara.js`. Es sólo la edad: la cesión de
tutela por dinero que cuenta el prototipo **no es canon**.

**Sándwich es un mini toy blanco de pelo rizado** — bichón o caniche
toy. Se pidió una vez como terrier de pelo duro y estaba mal.

**Y lo que el guion contradice quedó escrito sin arreglar**, para que
no se pierda otra vez:

- **Kenta** es el más grave. En el guion su familia le quiere y le
  ahoga; en la hoja huye de una casa que le hacía daño. Es el motivo
  contrario: su ruta hay que rehacerla.
- **Reiko** es sustitución entera. Ainsel, el fraude de sus socios y la
  prensa no existen. Unas 25 menciones.
  ⚠️ **Y ya choca con el álbum.** La foto `reiko_office` ahora son sus
  tacones de heels, pero en `data/story/reiko.js` (sesión «Ainsel»)
  ella la manda y dice «Esa era mi mesa. Monté una empresa…». Hasta que
  se rehaga su ruta, el jugador ve unos tacones y lee una oficina.
- **Ryu** aguanta con cambio de piel: hermana → hermano, 20 → 26.
- **Lara** cambia de piel y de color.

### 3.2 Motor

**La foto de perfil dejó de cambiar con la emoción**
(`src/engine/portraits.js`). Miraba `expressions[expr]` primero y el
avatar parpadeaba en cada mensaje. Se separó en `avatar()`, que es
fija, y `cara()`, que sí es expresiva y se usa en las tres
ilustraciones grandes.

**Los stickers pasaron de emoji a imágenes** (`src/engine/chat.js` +
`styles/main.css`). La lista vive en `EMOCIONES` y `MEMES` dentro de
`chat.js` — no en `data/`, que es donde se buscaría. Se muestran a
140 px de alto, que es lo que usa Mystic Messenger; a 54 px, como un
emoji, la marca de emoción se perdía.

**El texto de los tres documentos del álbum lo pone el código.** Vive
en `data/photos.js`, campo `doc`, y lo dibuja `src/engine/art.js`. El
artista pinta sólo el papel. Dos cosas hubo que resolver:

- El filtro de corrupción, a escala 9, se comía el texto entero. Baja a
  2 cuando hay documento.
- A un solo tamaño de letra, o no cabía a lo ancho del papel o no se
  leía en el visor. Va a dos: la letra pequeña a 3.4 y la línea que
  hunde a 5. Que además es como se lee un documento de verdad.

**Las dos anomalías que no se pueden pintar, hechas en código:**

- **`dup`** — «dos edificios con las mismas ventanas, píxel por
  píxel». A un modelo le sale *parecido*, y parecido es lo contrario.
  Ahora copia la región de verdad y la pinta dos veces.
- **`nosun`** — la luna que lleva tres semanas sin moverse. Se deja
  plana y con el borde duro, como una calcomanía.

  Y ahí apareció un fallo real: el disco iba clavado en (126, 26) y la
  luna de `ryu_window` está en (112, 36), así que a esa foto le pintaba
  un borrón negro en un trozo de cielo vacío. La posición sale ahora
  del dato de cada foto.

**Una regla que salió dos veces:** lo que el jugador tiene que leer
como prueba va **fuera** del filtro de glitch. El glitch es ambiente;
una prueba ilegible no prueba nada. Y en `dup` lo rompía del todo,
porque el desplazamiento deforma distinto cada zona y la copia dejaba
de ser idéntica al original.

### 3.3 Arte

**40 stickers instalados** en `assets/stickers/`: seis emociones por
personaje más cuatro propios de cada uno.

| | | | | |
|---|---|---|---|---|
| **Ryu** | `movil` | `fuera` | `pulgar` | `dormido` |
| **Kenta** | `senala` | `tira` | `suelo` | `ramen` |
| **Lara** | `sandwich` | `graba` | `corazon` | `desmayo` |
| **Reiko** | `aplauso` | `bebe` | `jade` | `unas` |

Tono: **monigote feo y gracioso, no cute**.

**4 fotos de perfil**, y cada una es distinta en su naturaleza, no sólo
en su dibujo:

| | Qué se ve | Por qué |
|---|---|---|
| **Ryu** | Su mano y un vaso en la barra de un bar | No enseña la cara. Es el único al que la app le apareció sola. |
| **Kenta** | Selfie haciéndose el malote | |
| **Lara** | Sándwich, su perro | No sale ella. Es lo que elegiría. |
| **Reiko** | Un selfie | Bailando se probó y no se leía a tamaño de avatar. |

**El álbum, en marcha.** 26 fotos en 16 escenas. Descontando el archivo
vacío, la foto repetida a propósito y la puerta que sale dos veces:
**23 imágenes base + 3 gemelas pintadas = 26**. Las otras cuatro
«gemelas» las hace el motor o reutilizan otra imagen: contar fotos con
versión corrupta no es contar encargos. Ese total es un inventario
técnico, no una obligación: `ryu_hosp` está bloqueada y `lara_paper`
descansa en una trama que no es canon (ver `ENCARGO-ALBUM.md`).

### 3.4 Herramientas

- **`tools/procesa_arte.py`** — quita el croma y recorta. Se arregló un
  fallo que borraba las marcas de emoción: al podar componentes sueltos
  se quedaba con la mancha mayor, y la burbuja o la exclamación
  flotante también son manchas sueltas.
- **`tools/criba_chibi.py`** — filtro de aceptación. Comprueba
  encuadre, marco, tono de piel contra el arte pintado, y dispersión de
  piel dentro del conjunto. Cada umbral lleva escrito de dónde sale.
- **`tools/procesa_ui.py`** — piezas de interfaz.
- **`tools/mide_luna.py`** — encuentra la luna en una foto pintada y da
  la línea de `luna` lista para pegar.
- **`tools/comprueba_guardado.js`** — la red de `state.js`: guardar,
  cargar y comprobar que vuelve lo mismo, más una huella de la forma
  del guardado. Verificado que **salta** ante un cambio de forma real y
  que **no** salta ante un comentario.

---

## 4. Las decisiones, con su motivo

**No deshacerlas sin hablarlo.**

| Decisión | Qué evita |
|---|---|
| El chibi es **sólo para stickers** | 27 piezas del jugador que ya no se encargan |
| El **arte final lo dibujan personas** | Pulir imágenes que se van a redibujar |
| El **álbum va en el registro del reparto** | Que la anomalía se lea como diferencia de estilo |
| La referencia es el **diseño de personaje**, no el avatar | Manos y brazos colados en escenas sin gente |
| **Todo está pintado**, también las fotos | El perro fotorrealista que descuadraba todo |
| El **creador de personaje** se dibuja por código | Encargar arte de algo que el jugador combina |
| El arte se pide **siempre a `portraits.js`** | Que `assets/` incompleto rompa la interfaz |

Las dos que más han cambiado el proyecto:

**El arte de personajes lo dibuja una artista real, ya confirmada**, y
el objetivo es que con el tiempo todo el arte sea de artistas. Lo que
hay en `assets/` son bocetos para poder ver el juego montado. Eso baja
el listón de cada imagen a «se entiende la idea» y sube el del encargo,
que es lo que de verdad se le pasa a alguien.

**El álbum va en el mismo registro que el reparto.** Las escenas de
prueba salieron en fondo de anime realista tipo Shinkai y quedaban bien
sueltas, y aun así están mal: las fotos no son decoración, son pruebas.
Si están pintadas por otra mano que los personajes, el jugador atribuye
la rareza al estilo y no al mundo — piensa «estas se ven distintas» en
vez de «aquí pasa algo».

---

## 5. Lo aprendido pidiendo arte

Está entero en `art-crudo/DECISIONES.md`. Lo que más ahorra:

**Una prohibición no gana contra el sujeto.** Tres veces falló lo
mismo, con la prohibición escrita en mayúsculas en el mismo prompt:

| Qué se pidió | Qué se coló |
|---|---|
| «Que la **sombra** haga la foto» | Un hombre entero de pie, con cara |
| «Un **konbini** de noche» | Pepsi, Coca-Cola, «CUP NOODLES» |
| «Una **foto** hecha con el móvil» | Marco de polaroid, inclinación, y la mano del fotógrafo |

Si lo que no quieres es parte de lo que has pedido, cambia lo que
pides.

**Cuándo parar.** Cuando cada tanda sale peor que la anterior, o cuando
el mismo fallo se repite tres veces. En la sombra de Ryu se gastaron
tres tandas en algo que ya se había entendido en la primera.

**Y nunca reparar a mano una imagen generada.** Es provisional y se va
a redibujar.

---

## 6. Huecos conocidos

Cosas que faltan y que no son obvias.

### Los tres `paper` no admiten fondo pintado

**La entrada de arte del álbum ya existe** (`artLayer()` en
`src/engine/art.js`): el fichero va a `assets/album/` y el campo `img` o
`imgCorrupt` a `data/photos.js`. Si el fichero falta, se ve el dibujo de
código. La coordenada de `luna` de `ryu_window` ya está medida sobre su
imagen; la de `dup` en `kenta_city` habrá que elegirla cuando tenga arte.

Lo que no admite imagen son los tres documentos: `artLayer()` sale antes
porque la imagen taparía el texto. Es un cambio técnico pendiente. No
urge: el contenido de esos papeles tampoco está validado.

### Lo que no verifica nadie

`tools/comprueba_guardado.js` cubre `state.js`, y la comprobación de
renderizado cubre `art.js` + `data/photos.js`. Fuera quedan
`conditions.js`, `story.js` y la lista de stickers de `chat.js`. Fue
deliberado — nadie los está tocando — pero conviene saberlo antes de
tocarlos.

### Las fechas no dan los años

El registro interno guarda la edad al entrar, y restando salen los años
que llevan dentro: Ryu 6, Kenta 5, Lara 1, Reiko recién llegada. Pero
las cuatro fechas de ingreso caben en diez meses. Se arregla moviendo
las fechas, y para eso falta saber **en qué año transcurre el juego**.
Las fechas y esa resta son del prototipo y están pendientes de
validación; se ven al llegar a la historia.

### C-1 es el jugador

Decidido desde el primer encargo. No es un hueco ni un pendiente.

---

## 7. El plan

### Ahora — terminar el álbum

1. ~~Construir la entrada de arte del álbum.~~ **Hecha.**
2. ~~Relanzar `kenta_cat`.~~ **Hecha y aprobada**, igual que `ryu_ramen`.
3. **Localizar la aprobación de las seis escenas sin contradicción
   detectada**: `ryu_fw`, `kenta_city`, `kenta_room`, `reiko_door`,
   `lara_fest` y `group_fest`. **Sin aprobación localizada; producción en
   espera.** No están rechazadas. La tabla está en `ENCARGO-ALBUM.md`, «Estado de lo que falta».
4. **No producir** `ryu_hosp` (bloqueada), `lara_paper` (no es canon) ni
   los papeles de Kenta y Reiko (pendientes de validación).

⚠️ **El álbum está parado hasta que Gabriela lo reanude.**

Cada tanda cuesta una vuelta de conversación: `cdn.openart.ai` no llega
desde la sesión, así que el agente lanza y Gabriela descarga el zip y
se lo pasa. Por eso se lanzan dos o tres y no veintitrés.

### Después — el arte de personajes

El encargo está escrito con los números reales: **20 piezas por
personaje, 80 en total**, y a qué tamaño se ve cada cosa (el avatar
sale en un círculo de 34 px cientos de veces por partida).

Orden de entrega, por veces que se ve: **avatares → stickers →
expresiones → retratos → videollamada**. El juego funciona con
`assets/` incompleto, así que se puede entregar por tandas y cada tanda
se ve inmediatamente.

### Al final, a propósito — la historia

Aplazado por decisión de Gabriela: *«Primero quiero salir de todo lo
visual»*. Cuando toque: rehacer la ruta de Kenta, sustituir la de
Reiko, y cambiar de piel a Ryu y a Lara.

---

## 8. Decisiones pendientes de Gabriela

Ninguna hay que tomarla ahora.

- **En qué año transcurre el juego.** Bloquea el arreglo de las fechas.
- **Si hacen falta más pieles.** Hoy hay una y no hay selector.

**`sys_chairs` ya no está aquí:** su arte está instalado y su
planteamiento es una decisión reportada (`BIBLIA.md`, «Reportado, falta
la fuente»).
