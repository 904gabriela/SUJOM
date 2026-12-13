# SUJOM — Traspaso

Para un agente nuevo que tiene el repositorio pero no la conversación.
Todo lo que hay aquí está comprobado contra el código, no supuesto.

Rama de trabajo: `claude/sujom-otome-game-uxw5ev`.
Comprobado contra la revisión `5da2be9`. El traspaso se actualiza con el
trabajo; mira `git log` para el estado. No te fíes del número de
commits que te dé `git rev-list --count`: los clones de sesión suelen
ser superficiales y lo dan truncado.

> Antes de nada: **`BIBLIA.md` manda.** Cuando el guion y ese documento
> no coincidan, el que está mal es el guion. Este traspaso describe el
> estado técnico; la biblia describe el mundo.

**El proyecto está en español**: el código, los comentarios, los
nombres de fichero de los assets, los documentos y los mensajes de
commit. Sigue igual. Los identificadores internos mezclan español e
inglés por herencia (`happy`, `shocked` conviven con `contento`,
`sorpresa`); no los unifiques, hay ficheros y guion atados a ellos.

---

# 1. PRODUCT GOAL

**ASSIST: Connected Hearts** es un juego otome que finge ser una app de
mensajería. Te descargas la app, creas tu perfil, conoces a cuatro
personajes, te escriben y te caen bien. Y luego una foto se repite, una
fecha no cuadra y alguien no se acuerda de algo que te contó.

Lo que en realidad es: ASSIST observa a alguien en redes, espera a
saber por dónde entra, le anuncia SUJOM de forma dirigida para que
descargarlo parezca idea suya, y acaba conectando su conciencia a una
máquina. Los cuatro personajes ya están dentro. Ellos creen que están
chateando.

**Filosofía central:**

> **Simple en la superficie porque la inteligencia complicada está
> debajo.**

En la práctica eso quiere decir: la pantalla es una app de chat
corriente y agradable. Todo lo raro se cuenta con detalles que el
jugador tiene que notar solo — una luna que no se ha movido, dos
edificios con las mismas ventanas encendidas, un contrato que dice más
de lo que parece. Nunca se explica. El romance va primero; el misterio
sale de dentro del romance.

---

# 2. CURRENT ARCHITECTURE

Esto es lo que hay de verdad hoy. No hay nada planificado descrito como
si existiera.

## No hay build

**No hay `package.json`, ni npm, ni bundler, ni framework.** Son
módulos ES servidos tal cual. Se arranca así:

    python3 -m http.server 8000
    # http://localhost:8000

`node_modules/` aparece sólo en el directorio temporal de trabajo, no
en el repositorio.

## Reparto de responsabilidades

    index.html          Arranque. Carga main.css + piel-noche.css.
    src/main.js         Bootstrap.
    src/ui/             Pantallas: shell, hub, chat-view, apps,
                        onboarding, tienda, album-util.
    src/engine/         Lógica: story, chat, state, conditions,
                        portraits, art, audio, tienda.
    data/               Contenido. Sin lógica.
    data/story/         Las rutas: ryu, kenta, lara, reiko,
                        common, secret, filler.
    tools/*.py          Python. Procesado de arte, no del juego.
    styles/             main.css + piel-noche.css.

Unas 10.500 líneas de JS. Lo más gordo son las cuatro rutas, ~1.000
líneas cada una.

## Las piezas que conviene entender antes de tocar nada

**`src/engine/state.js`** — La partida vive en `localStorage`, clave
`sujom.save.v1`, `SAVE_VERSION = 1`. Si la versión no cuadra, la
partida se descarta. No hay servidor ni base de datos: **todo es
cliente**.

**`src/engine/portraits.js`** — Capa de resolución de arte, y es la
pieza más importante del repositorio para no romper cosas. La interfaz
**nunca** pide una imagen directamente: la pide aquí. Si el personaje
declara un bloque `art` en `data/characters.js`, se usa el fichero; si
falta o falla al cargar, el `<img onerror>` lo sustituye por el SVG
generado por código. Consecuencia práctica: **el juego funciona con
`assets/` vacío**, y se puede ir metiendo arte pieza a pieza sin tocar
una línea de interfaz.

**`src/engine/art.js`** — Dibuja por código, en SVG, los retratos, los
chibis, las 16 escenas del álbum y las cámaras. Es el respaldo de todo
lo anterior, y en el álbum es lo que se ve en las entradas que todavía
no tienen arte pintado.

Dentro vive **`artLayer()`, la entrada de arte del álbum**, que es a
las fotos lo que `portraits.js` a los personajes. Lee `img` /
`imgCorrupt` de `data/photos.js` y mete un `<image>` **dentro del mismo
grupo** donde se dibuja la escena SVG. Esa colocación es la que mantiene
el glitch y las anomalías funcionando encima del arte. Así que una
imagen aprobada entra en dos pasos —el fichero en `assets/album/` y el
campo en `data/photos.js`— sin tocar interfaz.

**El respaldo depende de `onerror="this.remove()"`**, que el elemento
lleva. No sobra: sin él, cuando el fichero falta, Chromium pinta su
icono de «imagen rota» estirado a 160×160 y tapa la escena SVG, o sea
que el respaldo no respalda. El elemento se quita a sí mismo y entonces
se ve el dibujo. Comprobado en el navegador; en node no se aprecia,
porque allí nadie carga la imagen.

⚠️ **El comentario de bloque de `artLayer()` dice «pero sin `onerror`»
y está desfasado**: contradice al código que hay doce líneas más abajo.
Si los dos no coinciden, manda la implementación.

**La excepción son los tres `paper`:** `artLayer()` sale con
`if (def.doc) return ''`. Ver la ⚠️ de la sección 5.

**`src/engine/story.js`** — Registro de sesiones, desbloqueos, reloj
interno, fases y no-leídos. `audit()` y `stats()` existen y son útiles
para inspeccionar.

**`src/engine/conditions.js`** — `meets(req)` decide si algo está
desbloqueado; `lockHint()` explica por qué no.

**`src/engine/chat.js`** — Además del chat, aquí vive **la lista de
stickers**, en `EMOCIONES` y `MEMES`. No está en `data/`, que es donde
la buscarías. Si añades un sticker, se declara ahí o no se dibuja.

## Pieles

Hay **una sola**, `styles/piel-noche.css`, y va cargada
incondicionalmente desde `index.html`. **No hay selector de pieles.**
Si alguna nota vieja menciona «lila», «lavanda» o «noche cálida», son
ideas, no código.

---

# 3. IMPORTANT ARCHITECTURAL DECISIONS

Decisiones tomadas, con su motivo. **No deshacerlas sin hablarlo.**

1. **El arte se pide siempre a `portraits.js`**, nunca directamente.
   Es lo que permite mezclar arte real y respaldo generado.

2. **Nada de lo que hay en `assets/` es arte final.** Son bocetos para
   ver el juego montado. El arte de los personajes lo va a dibujar una
   artista real, ya confirmada, y el objetivo es que con el tiempo todo
   el arte sea de artistas. Consecuencia: **no merece la pena pulir una
   imagen generada de personaje**; se va a redibujar. El encargo
   (`art-crudo/ENCARGO-PERSONAJES.md`) sí merece cuidado, porque es lo
   que se le pasa a una persona.

3. **El chibi es sólo para los stickers.** No se encarga arte chibi del
   jugador: ni cabezas, ni ropa, ni vestidor.

4. **El creador de personaje se dibuja por código a propósito** —ocho
   colores de pelo, seis de piel, cuatro peinados— para no encargar
   arte de algo que el jugador combina.

5. **El texto de los documentos del álbum lo pone el código**, desde
   `data/photos.js`. El artista pinta el papel; las palabras las pone
   el motor. Así se corrigen sin volver a encargar nada, y de rebote:
   a 107 px el texto se convierte solo en un bloque ilegible, que es
   justo lo que parece un documento visto de lejos.

6. **Dos anomalías se hacen en código y no se pueden pintar:**
   - `dup` — «dos edificios con las mismas ventanas, píxel por píxel».
     A un pintor le sale *parecido*, y parecido es lo contrario de lo
     que dice la nota. El código copia la región de verdad.
   - `nosun` — la luna que lleva tres semanas sin moverse.

   ⚠️ **Las dos llevan coordenadas en `data/photos.js`** (`luna:
   [cx,cy,r]`, `dup: {de,a}`) **en el espacio del SVG, 160×160.** Al
   entrar arte pintado hay que rehacerlas, y el estado de cada una no
   es el mismo:

   - **`luna` — hecho.** Existe `tools/mide_luna.py`, que la encuentra
     en la imagen pintada y escribe la línea lista para pegar (y dice
     que no está seguro en vez de inventar un número). La única foto
     afectada, `ryu_window`, ya tiene arte y su coordenada está medida
     sobre el `.jpg`, anotado en `photos.js`. El resultado visual
     dentro del juego no está verificado.
   - **`dup` — implementado y validado en su día; pendiente de
     revalidar.** Funciona sobre raster sin tocar nada, porque `dup`
     clona el grupo de la escena con `<use href="#esc">` y eso arrastra
     el `<image>` que mete `artLayer()`. **Se comprobó en navegador**
     en el commit `e13bd38`, midiendo los dos bloques: 12.512 píxeles
     idénticos, 0 diferencias, y 16 filas discrepantes sólo donde la
     banda de glitch cruza cada copia a distinta altura —algo que ya
     pasaba con el dibujo vectorial—. **Esa prueba no se ha repetido en
     esta revisión y no garantiza el estado actual.** Queda pendiente
     revalidarla con el arte definitivo de `kenta_city`, la única
     entrada con coordenadas, que aún no tiene imagen. Y no hay
     herramienta a propósito —elegir qué dos trozos son «el mismo
     edificio» es composición—, así que al llegar esa base hay que
     volver a elegirlas a ojo.

7. **Lo que el jugador tiene que leer como prueba va fuera del filtro
   de corrupción.** El glitch es ambiente; una prueba ilegible no
   prueba nada. Esta regla apareció dos veces: con el texto de los
   documentos y con las anomalías.

8. **Un umbral sólo entra en `tools/criba_chibi.py` cuando hay un fallo
   real detrás y un hueco medido que lo separe.** Una versión anterior
   de ese filtro sacó los umbrales de piezas de otro tipo y tumbó ocho
   piezas buenas seguidas. Cada constante lleva escrito de dónde sale.

9. **Todo es cliente.** No hay servidor, ni base de datos, ni API, ni
   cuentas. La única persistencia es `localStorage`. Si alguna vez hace
   falta backend, es una decisión nueva y grande, no un detalle de
   implementación.

---

# 4. CURRENT TESTS / REGRESSION SUITES

**No hay suite, y sigue sin haberla a propósito.**

- No hay `package.json`, así que **no hay scripts de test**.
- No hay ficheros `*.test.js`, `*.spec.js` ni carpeta de tests.
- No hay runner, ni CI, ni linter configurado.

Hay **una sola comprobación**, y cubre un solo fichero:

    node tools/comprueba_guardado.js

Mira `src/engine/state.js` y nada más. El motivo de que exista sólo
ésa: es el único sitio del proyecto donde un error **destruye un dato
real del jugador, y en silencio**. Si alguien cambia la forma del
guardado y no sube `SAVE_VERSION`, `load()` se lo come sin quejarse y
la partida se pierde sin que nadie se entere. Comprueba cuatro cosas:

1. Que la forma del guardado no ha cambiado a escondidas. Lleva una
   huella (`FORMA_ESPERADA`) del árbol de campos; si la forma cambia y
   `SAVE_VERSION` sigue igual, **falla con código 1**.
2. Ida y vuelta: llena la partida con las funciones públicas, guarda,
   la carga desde una instancia nueva del módulo y compara campo por
   campo.
3. Que una partida de otra versión, o ilegible, se rechaza sin
   reventar.
4. Que el guardado con retardo (220 ms, el que usa casi todo) acaba
   escribiendo.

**`conditions.js`, `story.js`, `chat.js` y la interfaz no los mira
nadie**, y es una decisión de Gabriela, no un descuido: no los está
tocando nadie y lo que viene es arte del álbum. Cuando alguien
vaya a tocar esos sistemas, se cubren entonces. **No montes una suite
ni añadas `package.json`** sin preguntar.

## Cómo se ha verificado el trabajo hasta ahora

Manualmente, y conviene seguir igual mientras no se decida otra cosa:

1. **Comprobación de renderizado** — importar los módulos con `node` y
   comprobar que todo devuelve SVG. Por ejemplo:

       node -e "import('./data/photos.js').then(async m=>{
         const {photo}=await import('./src/engine/art.js');
         for(const id in m.PHOTOS) for(const c of [true,false])
           if(!photo(m.PHOTOS[id],{corrupt:c}).startsWith('<svg')) throw new Error(id);
         console.log('ok');
       })"

   Al escribir esto: **las 26 fotos renderizan limpias y corruptas.**

2. **Captura con Playwright** desde el directorio temporal, montando
   los módulos reales y el CSS real, para mirar el resultado a los
   tamaños de verdad. Chromium está en `/opt/pw-browsers/chromium`.

3. **El juego, en el navegador**, con `python3 -m http.server`.

Montar una suite de verdad es una decisión que **no se ha tomado**.
No la tomes tú sin preguntar.

> Si tocas `src/engine/state.js`, pasa `node tools/comprueba_guardado.js`
> antes de dar nada por bueno. Es la única red que hay.

---

# 5. NEXT TASK — VERY IMPORTANT

> **No empieces rediseñando la arquitectura.** No hace falta, y las
> decisiones de la sección 3 tienen motivo. El trabajo pendiente es de
> contenido, no de estructura.

## Cómo se genera el arte — léelo antes de pedir una imagen

Esto no es opcional para la tarea siguiente, y tiene una limitación que
sorprende:

**No puedes ver las imágenes que generas.** El dominio
`cdn.openart.ai` no es alcanzable desde la sesión (comprobado: la
petición no llega). El bucle real es:

1. Lanzas la generación con la herramienta MCP de OpenArt.
2. **Gabriela** descarga el zip del resultado y te lo manda.
3. Lo descomprimes y *entonces* puedes mirarlo.

O sea que **cada tanda cuesta una vuelta de conversación**. No lances
veintitrés imágenes de golpe: lanza dos o tres, fija el tono con su
visto bueno, y luego produce en serie. Y no describas una imagen que no
has visto como si la hubieras visto.

**Lo que se usa:**

- Modelo `byte-plus-seedream-4-5`, modo `image2image`, 1:1, 2K.
- Referencias de estilo ya subidas a la cuenta — el mapa está en
  `art-crudo/LEEME.md`:

      IMG_9046 → Reiko      IMG_9048 → Lara
      IMG_9047 → Ryu        IMG_9049 → Kenta

  Se pasan **aunque en la imagen no salga nadie**. Es lo que evita que
  el modelo devuelva una foto de verdad, que desentona con todo lo
  demás (`BIBLIA.md`, «Todo está pintado, también las fotos»).

- `tools/procesa_arte.py` quita el croma y recorta.
  `tools/criba_chibi.py <personaje> <carpeta>` criba antes de mirar
  pieza a pieza, y avisa si el tono de piel se dispersa dentro de un
  conjunto.

**El reparto de trabajo:** Gabriela pone y aprueba la dirección de
arte; tú la conviertes en aplicación. Cuando algo es una decisión
suya —el año del juego, si hacen falta más pieles, si el C-01 significa
algo— se pregunta, no se elige. La lista al día está en `ESTADO.md`
§8; aquí no se duplica para que no se desincronicen. Lo del
laboratorio, que estuvo abierto, ya está cerrado: ver `DECISIONES.md`,
«El laboratorio: DECIDIDO».

**Los encargos escritos** están en `art-crudo/`:
`ENCARGO-PERSONAJES.md` (lo que se le pasa a la artista),
`ENCARGO-ALBUM.md`, `ENCARGO-CHIBI.md`, `PROMPTS-CHIBI.md` y
`LEEME.md`.

📌 **`art-crudo/DECISIONES.md` es obligatorio antes de pedir una
imagen.** Su sección «La palabra arrastra su equipaje» es la que más
tiempo ahorra: las dos escenas de prueba del álbum se perdieron por
eso, y las dos llevaban la prohibición escrita en mayúsculas en el
mismo prompt. Los encargos dicen *qué* pedir; ése dice *qué ha funcionado
y qué se ha rechazado, con el motivo*. Lleva lo que sólo existía en la
conversación: los cuatro avatares y por qué cada uno es lo que es, los
rechazos con lo que enseñó cada uno, la regla de cuándo parar de
reintentar, y lo que sigue sin decidir. Sin él se repiten errores ya
pagados.

## Lo inmediato: el álbum

El plan está escrito en `art-crudo/ENCARGO-ALBUM.md`. Resumen:

- Son **26 entradas** en `data/photos.js`, en 16 escenas. Pero las
  entradas no son el encargo.
- Descontando el archivo vacío, la foto repetida a propósito y la
  puerta que sale dos veces, el encargo son **23 imágenes base + 3
  variantes pintadas**. Las otras tres «gemelas» las hace el motor
  (`nosun`, `dup`) o reutilizan otra imagen (`lara_momo2`): contar
  fotos con versión corrupta no es contar encargos.
- **Instaladas 13 bases + 1 variante. Quedan 10 bases + 2 variantes**,
  y entre esas diez bases están los **tres fondos de papel**.
- **Hecho ya:** el texto de los tres documentos (lo pone el código) y
  las dos anomalías de código.

  ⚠️ Pero **el papel pintado de los tres documentos todavía no entra**:
  `artLayer()` hace `if (def.doc) return ''`, porque una imagen en esa
  capa taparía el texto que el jugador tiene que leer. Hay que partir
  la escena `paper` en papel y texto y meter la imagen entre los dos.
  **Hazlo antes de encargar los tres fondos**, no después.
- **`ryu_ramen` — APROBADA.** Estuvo rechazada dos veces: primero por
  marcas comerciales (Pepsi, Coca-Cola, «CUP NOODLES») y después
  porque, ya sin marcas, la escena no decía «tienda» ni «barato». Se
  resolvió repartiendo el trabajo: el envase dice que es barato, el
  fluorescente dice que es una tienda, y los estantes no salen porque
  la cámara mira a la ventana. Está contado entero en
  `art-crudo/DECISIONES.md`, sección «Lo barato se cuenta con el
  envase y la luz». El exif `lugar: 'Konbini Aoi'` sigue valiendo.
- **`kenta_cat` — APROBADA**, y es la que más enseñó. Costó tres
  relanzamientos porque el fallo no estaba en el prompt: se pasaba como
  referencia de estilo el **avatar** de Kenta, que es un selfie con el
  brazo estirado. Por eso salían manos y brazos en una escena sin
  nadie. **La referencia del álbum es `portrait.png`, el diseño de
  personaje, nunca `avatar.png`** — está en `BIBLIA.md` y en
  `DECISIONES.md`, «La referencia arrastra su equipaje».
- **Pendiente:** 10 bases y 2 variantes. En orden: primero las **7
  bases que no son papel** —`ryu_fw` `ryu_hosp` `kenta_city`
  `kenta_room` `lara_fest` `reiko_door` `group_fest`—, luego las **2
  variantes** (`ryu_fw` y `kenta_room`), y los **3 fondos de papel**
  sólo cuando la escena `paper` admita imagen. No las lances de golpe.

**Antes de pedir la primera:** las cuatro reglas que costaron estas dos
escenas están en `art-crudo/DECISIONES.md` y se resumen en que el
modelo obedece al sujeto y a la referencia, no a las prohibiciones. Si
sólo puedes recordar dos: la referencia es el diseño de personaje, y el
registro se comprueba abriendo los `portrait.png` en vez de fiarse de
cómo lo describe un documento.

Receta que funciona, de `ENCARGO-ALBUM.md`: pasar arte pintado de un
personaje como referencia de estilo **aunque en la imagen no salga
nadie** (si no, el modelo devuelve una foto de verdad y desentona con
todo lo demás), y prohibir explícitamente texto, marca de agua, marco
decorativo, borde blanco y efecto polaroid.

Y una limitación del bucle que cuesta una vuelta de conversación cada
vez: **tú no ves lo que generas.** `cdn.openart.ai` no es alcanzable
desde la sesión; Gabriela descarga el zip y lo manda. Lo que sí
puedes hacer en cuanto lo tengas es mirarlo **a 107 px**, que es el
tamaño que decide: redimensiona con Pillow y ponlas en fila para
compararlas. Varias piezas se han elegido así, y una tanda entera se
descartó por leerse bien a 2048 y quedarse en mancha a 107.

## Lo aplazado a propósito

**La historia y el trasfondo**, por decisión de Gabriela: *«Primero
quiero salir de todo lo visual»*. `BIBLIA.md` lista lo que el guion
contradice — la ruta de Kenta hay que rehacerla, la de Reiko es
sustitución entera, Ryu y Lara necesitan cambio de piel. **No lo
empieces sin que te lo pida.**

## Un número que falta y bloquea las fechas

`BIBLIA.md` lo explica: las edades de ingreso dan cinco y seis años
dentro, pero todas las fechas caben en diez meses. Se arregla moviendo
las fechas, y para moverlas hace falta saber **en qué año transcurre el
juego**, que no está escrito en ningún sitio. Es una decisión de
Gabriela.

---

# NEXT AGENT INSTRUCTIONS

1. Read this file.
2. Inspect the current repository.
3. Verify material claims against code before modifying anything.
4. Do not repeat already-completed audits unless evidence contradicts
   the handoff.
5. Continue from NEXT TASK.
6. **Preserva la partida del jugador.** El único dato real que se
   puede destruir es la partida en `localStorage`, clave
   `sujom.save.v1`. Si cambias su forma, sube `SAVE_VERSION` y migra —
   si no, la partida se descarta al cargar y el jugador pierde todo.
7. **Haz commit antes de sobrescribir.** No hay base de datos ni
   migraciones: aquí el trabajo se pierde sobrescribiendo ficheros.
   Antes de tocar `assets/` o de reescribir contenido en `data/`,
   asegura lo que hay.
