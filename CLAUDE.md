# CLAUDE.md — Proyecto «navidad»

Regalo de Navidad para **Sara** (apodo: **Bitxo**). Dos apartados:

| Carpeta | Qué es |
|---|---|
| `adviento/` | **Principal.** Calendario de adviento web (1–24 de diciembre) publicado en GitHub Pages. |
| `taller-ascii/` | Laboratorio de código: dibujos ASCII, animaciones de terminal, conversor foto→ASCII y patio de pruebas. |

El usuario habla en castellano conmigo. **Todo lo que ve Sara está en catalán.**

---

## Decisiones tomadas (entrevista inicial, 23-11-2026)

- **Formato:** web estática en GitHub Pages, pensada primero para móvil (ella la abrirá en el móvil y la puede añadir a la pantalla de inicio).
- **Días:** 24 casillas (1–24 de diciembre de 2026). Cada casilla **solo se abre en su fecha o después**, en hora de `Europe/Madrid`. Los días pasados siguen abiertos.
- **Estilo:** Navidad acogedora: colores cálidos (rojo vino, verde abeto, crema, dorado), nieve suave cayendo y casillas con forma de regalo o puerta. Sin estridencias.
- **Tipos de contenido** (se mezclan a lo largo del mes):
  - `missatge`: mensaje de amor o recuerdo, con foto opcional.
  - `joc`: minijuego o reto (trivia sobre ellos, adivinanza, puzle, memory, sopa de letras...).
  - `cupo`: cupón canjeable («Val per...») que se guarda en la cartera.
  - `humor`: bromas internas, memes o dibujo ASCII gracioso.
- **Día 14 = cumpleaños de Sara.** Es el día más especial:
  - El regalo **aún no está decidido**. Todo lo relacionado con él va en el campo `regal` del contenido y debe poder cambiarse sin tocar código.
  - En los días anteriores (por defecto el **10, 12 y 13**, configurable) aparece una **pista** del regalo, con un diseño propio («Pista 1/3»).
  - El día 14 abre una pantalla de cumpleaños distinta del resto: celebración (confeti o velas que se soplan con un toque), mensaje largo y un cierre del tipo «La sorpresa final te la dono jo 🎁». **La web no revela el regalo:** lo entrega él en persona.
- **Extras elegidos:** cartera de cupones (`localStorage`, con botón «Bescanviar» y fecha de canje) y música y sonidos (villancico suave opcional con botón de silencio, y un sonido al abrir casilla; el audio solo empieza tras un toque, por las políticas de los navegadores).
- **Extras descartados por ahora:** cuenta atrás del cumpleaños y easter eggs. No añadirlos sin preguntar.
- **Contenido:** el usuario aporta ideas y recuerdos y **Claude redacta** los 24 días en catalán, con tono cariñoso, divertido y natural (nada cursi en exceso). Las ideas llegan a través de `ideas.plantilla.md`, que él rellena en `privado/ideas.md` o me pega en el chat.

## Privacidad: muy importante

El repositorio es **público** (requisito de GitHub Pages gratis), así que:

1. El contenido real de los días vive **solo** en `privado/` (en `.gitignore`). **Nunca hacer commit de texto, fotos ni ideas personales en claro.**
2. `herramientas/xifrar.mjs` cifra `privado/contingut.json` (y las fotos de `privado/fotos/`) y genera `adviento/contingut.enc.json`, que es lo único que se sube.
3. Cifrado: **AES-GCM 256** con clave derivada por **PBKDF2-SHA256** (≥ 250 000 iteraciones, salt aleatorio) a partir de la **respuesta a una pregunta personal**. Antes de derivar la clave, la respuesta se normaliza: minúsculas, sin acentos y sin espacios sobrantes.
4. La pregunta (no la respuesta) va en claro en `adviento/config.json`. La respuesta **nunca** se escribe en el repo ni en el código; el script la pide por terminal o por la variable `NAVIDAD_CLAU`.
5. Cuando ella acierta, la clave derivada se guarda en `localStorage` para no volver a pedirla.
6. El bloqueo por fecha es solo en el cliente (se puede saltar cambiando la hora del móvil). Se acepta; no hace falta más.
7. Antes de cada commit: `git status` y comprobar que no se cuela nada de `privado/`.

## Estructura

```
navidad/
├── CLAUDE.md
├── README.md
├── ideas.plantilla.md        # preguntas guiadas para recoger recuerdos (sin respuestas)
├── .gitignore                # incluye privado/
├── privado/                  # NO se sube
│   ├── contingut.json        # los 24 días en claro
│   ├── ideas.md              # respuestas del usuario
│   └── fotos/
├── herramientas/
│   └── xifrar.mjs            # cifra privado/ → adviento/contingut.enc.json
├── adviento/                 # raíz publicada en GitHub Pages
│   ├── index.html
│   ├── config.json           # pregunta, fechas, días de pista, zona horaria
│   ├── contingut.enc.json    # contenido cifrado (generado)
│   ├── contingut.exemple.json# ejemplo con contenido inventado, para desarrollo
│   ├── css/  js/  assets/audio/
├── taller-ascii/
│   ├── dibujos/              # arte ASCII .txt reutilizable en el calendario
│   ├── animaciones/          # animaciones de terminal (nieve, árbol, fuegos)
│   ├── conversor/            # foto → ASCII
│   └── patio/                # experimentos libres
└── .github/workflows/pages.yml  # despliega adviento/ en Pages
```

## Stack y convenciones

- **Calendario:** HTML, CSS y JavaScript sin framework ni bundler (módulos ES nativos). Solo Web Crypto para el cifrado y Web Audio o `<audio>` para el sonido. Dependencias externas, las mínimas: nada de CDNs de terceros si se puede evitar.
- **Herramientas:** Node ≥ 20 (`xifrar.mjs`, sin dependencias npm).
- **Taller ASCII:** Python 3 (Pillow para el conversor). Cada script se ejecuta solo y tiene una línea de uso al principio.
- Los dibujos de `taller-ascii/dibujos/` se pueden incrustar en los días de tipo `humor` o `missatge` (campo `ascii`), siempre en un bloque monoespaciado.
- Código e identificadores en catalán o en inglés (lo que salga natural); los textos visibles, **siempre en catalán**.
- Accesible y ligero: botones grandes, contraste suficiente, que funcione bien en un móvil antiguo y que respete `prefers-reduced-motion` (sin nieve ni confeti animados).
- Desarrollo local: `npx serve adviento` o `python3 -m http.server -d adviento`. En `localhost` existe un **modo prueba** (`?prova=1`) que ignora el bloqueo por fecha y carga `contingut.exemple.json`. En producción no debe funcionar.

## Formato de `contingut.json`

```json
{
  "regal": {
    "diesPista": [10, 12, 13],
    "pistes": ["Pista 1...", "Pista 2...", "Pista 3..."],
    "missatgeAniversari": "Text llarg del dia 14...",
    "tancament": "La sorpresa final te la dono jo 🎁"
  },
  "dies": {
    "1": { "tipus": "missatge", "titol": "...", "text": "...", "foto": "fotos/01.jpg" },
    "2": { "tipus": "cupo", "titol": "Val per...", "text": "...", "condicions": "..." },
    "3": { "tipus": "joc", "joc": "trivia", "preguntes": [ { "q": "...", "opcions": ["..."], "correcta": 0 } ], "premi": "..." },
    "4": { "tipus": "humor", "text": "...", "ascii": "dibujos/bitxo.txt" }
  }
}
```

Si un día tiene pista (`diesPista`), se muestra **además** de su contenido normal.

## Fechas clave

- Hoy: 23-11-2026. **Fecha límite para publicar: 30-11-2026** (el 1 de diciembre ella abre la primera casilla).
- Orden de trabajo: 1) estructura y web funcionando con el contenido de ejemplo → 2) cifrado y despliegue → 3) recogida de ideas y redacción de los 24 días → 4) taller ASCII (puede seguir creciendo en diciembre).

## Estado (24-11-2026)

- Web hecha y probada con Playwright en un móvil emulado: bloqueo, graella, juegos (trivia, endevinalla, memory), cupones y cartera, pistas, pantalla del 14 y música.
- (Superado el 30-11: ya está el contenido real.) Antes, `contingut.enc.json` era el ejemplo cifrado con la clave de prueba «prova».
- Probar en local: `python3 -m http.server -d adviento 8123` y abrir `http://localhost:8123/?prova=1&dia=14` (el parámetro `dia` simula la fecha).
- El workflow de Pages elimina `contingut.exemple.json` antes de publicar.

## Estado (24-11-2026, tarde)

- El usuario ha rellenado la plantilla: sus respuestas están en `privado/ideas.md` (NO se suben: contienen datos personales y planes que ella no debe ver).
- Los 24 días están redactados en `privado/contingut.json` (en catalán). Muchos días coinciden con «dos meses» de fechas suyas y el 24 hace tres meses que se conocieron.
- **No usar en los textos palabras sobre el estado de la relación** (p. ej. «nòvia/xicota») hasta que el usuario lo indique.
- Nuevo tipo de juego: `"joc": "sopa"` (sopa de letras) con `"paraules": [...]`.
- `privado/` solo existe en la sesión de Claude y en el ordenador del usuario: cuando cambie, hay que pasarle una copia.

## Estado (25-11-2026)

- **Vista previa privada** (artifact de claude.ai, solo la ve el usuario) con el contenido real y un selector de fecha: se monta en el scratchpad copiando `adviento/` con `modeProva = true` y la fecha por `#dia-N`. Republicarla cada vez que cambie el contenido o el código.
- **Carta del día 14:** la escribe el usuario en un documento de Claude Docs («Carta per a la Bitxo (dia 14)»). Cuando avise, copiarla a `regal.missatgeAniversari` (y `regal.tancament` si cambia la frase final).
- **Juegos con castigo:** trivia con menos de la mitad de aciertos, memory con demasiados intentos o rendirse en la adivinanza (botón tras 3 fallos) → recuadro de castigo + «Tornar-ho a provar»; el premio solo se ve al ganar. Castigo propio por día con el campo `castig`; si no hay, uno genérico de `vistes.js`.
- **Música:** popurrí de villancicos de dominio público (Jingle Bells, We Wish You a Merry Christmas, Deck the Halls) en caja de música (Web Audio).
- **Estilo de los textos:** usar «convido», nunca «invito».
- **Animaciones 3D en ASCII** (`adviento/js/animacions.js`): campo `"animacio"` en un día, `"nom"` o `{"nom": "cotxe", "pluja": true}`. Todas son fotogramas precalculados (`adviento/anim/<fitxer>.json`) que un canvas reproduce en bucle; cada fichero se descarga solo al abrir su día, se para al cerrarlo y respeta `prefers-reduced-motion`.
  - `arbre3d` → `anim/arbre.json`, generado con `taller-ascii/animaciones/exporta_web.py adviento/anim/arbre.json --mida 60x40 --fps 10 --segons 28 --missatge ""`.
  - `cor`, `cotxe`, `cotxe` + `pluja`, `patins`, `cafe`, `avio`, `marieta`, `foc`, `focs` → `taller-ascii/animaciones/escenes3d.py [nom…] [--png]`: motor 3D común (cámara libre, z-buffer a 2×4 subpíxeles, glifos por forma, luces, halo) y una clase por escena. Cada escena es un bucle perfecto (todo lo que se mueve tiene períodos enteros dentro de `durada`).
  - Lección de composición: a esta resolución funciona un protagonista grande sobre fondo negro; los suelos y fondos van como «polvo de puntos» tenue (poca densidad y `ao` bajo), nunca como superficies planas densas (salen rayas `=`).
- **Cortometraje «Nadal a Barcelona»** (`taller-ascii/animaciones/pelicula.py`, solo taller, no va en el calendario): 90 s a 240×68, 5 escenas (coche por el Eixample con luces y la Sagrada Família al fondo → pareja paseando de la mano → patinando → 28 s ante el árbol gigante, que es el `arbre_giratori` ×3,4 → la cámara se aleja hasta 64 m y 15 m de altura: Barcelona de noche, plaza con mercado de Navidad, patinadores, árbol y pista, y «BON NADAL» en ASCII en el cielo, con contorno oscuro), nevando. Muestras sueltas: `--png CARPETA --temps 72,85`. Para rehacer solo el final: `--reaprofita VIEJO.html --des-de 68` (copia los fotogramas anteriores).
- **Ciudad del plano final** (`taller-ascii/animaciones/ciutat_bcn.py`): manzanas del Eixample a escala real (113 m, chaflanes de 20 m) con edificios de alturas distintas, ventanas y tiendas encendidas, patio de manzana, farolas en todas las calles, dos calles con guirnaldas, tráfico, Sagrada Família (torres, estrella de la torre de María, cruz de la de Jesús, vidrieras), Torre Glòries con LED de colores, Collserola con el Tibidabo y la torre de comunicaciones, luna y estrellas. Los monumentos se colocan por fracción de pantalla de la cámara final (`pantalla(x, dist)`) para que no queden bajo el cartel.
  - Lección: la ciudad solo se lee como **luces sobre negro**. Paredes y azoteas son «oclusores» (puntos negros con `ao=0`: tapan lo de detrás sin pintar nada); con paredes de polvo o azoteas nevadas sale textura de `:::`/`===` y el árbol se pierde. Un plano aéreo alto tampoco funciona a esta resolución: todo queda diminuto. Funciona cámara baja (≈15 m) con el árbol de protagonista contra el cielo.
  - El motor tiene `boira_lluny`: más allá de esa distancia (luna, estrellas) no se aplica la niebla. Ella rubia (1,65 m), él una cabeza más alto (1,88 m). Sale como HTML para el PC (fotogramas gzip; el archivo no se sube al repo). El motor de `escenes3d.py` tiene `boira` (niebla por distancia) para que la profundidad se lea.
- El usuario irá dejando comentarios durante los días: aplicarlos en `privado/contingut.json`, republicar la vista previa y pasarle la copia nueva.

## Estado (30-11-2026)

- **Pistas del regalo quitadas** (el usuario aún no sabe qué regalarle): en `privado/contingut.json`, `regal.diesPista` y `regal.pistes` están vacíos, así que los días 10, 12 y 13 no muestran pista y el 14 no enseña «Recordes les pistes?». El cierre «La sorpresa final te la dono jo 🎁» se mantiene. Para volver a ponerlas: rellenar `diesPista` (p. ej. `[10, 12, 13]`) y `pistes`, sin tocar código. Las pistas de las adivinanzas (botón «Una pista, sisplau» de los días 11, 13 y 15) no tienen nada que ver y siguen.
- **Carta del día 14 copiada** del documento de Docs a `regal.missatgeAniversari`, y `regal.tancament` cambiado por la frase final que el usuario puso en ese documento (solo en `privado/`: insinúa la sorpresa, no escribirla nunca en el repo). La frase final ya no va en grande: `.tancament` en cursiva, 1.15rem, casi como el texto de la carta.
- Corregido: sin pistas, `pistes.length && …` metía un «0» entre la carta y la frase final (`replaceChildren` no filtra valores vacíos; ahora se filtran).
- **Contenido real cifrado y publicado** (`xifrar.mjs --nou-salt`, 310 000 iteraciones) y `config.json` con la pregunta de verdad: «Com es dirà el nostre gos?». La respuesta la sabe el usuario; no escribirla nunca en el repo, en commits ni en `CLAUDE.md`. Probado sin modo prueba: respuesta mala rechazada, la buena con mayúsculas y espacios abre, recuerda la clave, el 1-12 solo abre el día 1 y el 14 enseña la carta.
- Para volver a cifrar tras un cambio en `privado/contingut.json`: `node herramientas/xifrar.mjs` (sin `--nou-salt`, así ella no tiene que volver a escribir la respuesta).
- **Música en el iPhone:** el Web Audio en directo no sonaba en su iPhone (iOS antiguo: silencio, estados `interrupted`, navegadores dentro de apps). Ahora `so.js` «graba» el popurrí una vez con `OfflineAudioContext` (≈51 s, 22 050 Hz, WAV de 2,2 MB normalizado a pico 0,9) al abrir el calendario y el botón lo reproduce con un `<audio>` en bucle: suena con el interruptor de silencio y en cualquier navegador. Si se pulsa antes de que esté grabado, el toque desbloquea el `<audio>` con silencio y la música entra al acabar. Los efectos siguen con Web Audio (respetan el silencio). Comprobado en Chromium leyendo el WAV y el estado del `<audio>`; no se puede oír desde la sesión.

## Estado (12-12-2026)

- **Talonario de vales para imprimir** (regalo de **cumpleaños**, no de Navidad: nada de «Nadal» en los textos; la portada dice «Pel teu aniversari»; la estética se mantiene): todo en `privado/talonari/` (no se sube). `vals.json` = textos en catalán (33 vales **solo con el título**, sin descripción ni condiciones (alguno, si él lo pide, con una línea pequeña debajo: campo `condicions`): los 2 del calendario ya abiertos el 12-12, días 2 y 9, sin etiqueta del calendario, 29 más y 2 comodines al final; un paréntesis al final del título va en su propia línea, en cursiva y más pequeño; portada, instrucciones, contraportada). Todo en **mayúscula inicial y el resto en minúscula** (sin versalitas ni `text-transform: uppercase`), salvo nombres propios y marcas. `node privado/talonari/genera.cjs` → `talonari.pdf`: **vales pequeños de 105 × 49,5 mm** (el usuario los quería mucho más pequeños): 12 por A4 (2 columnas × 6 filas), 3 A4 justos. El diseño se hace a 210 × 99 mm y se reduce con `zoom: .5` en `.tira` (las letras pequeñas están a ~11–13 pt antes del zoom para que queden a ~5,5–7 pt). Matriz de 22 mm (número, icono y «Bescanviat el» con tres casillas) y línea de puntos a 25 mm del borde izquierdo de cada vale. Fuentes OFL (Playfair Display, Dancing Script) en `privado/talonari/fonts/`. Los demás vales del calendario (20, 22, 23) se añaden solo cuando ella haya abierto esos días.

- **Memory (día 8):** en su iPhone las cartas giradas salían vacías (emoji oculto con `color: transparent` + giro 3D `rotateY`, que Safari antiguo no repintaba). Ahora el emoji va en `<span class="simbol">` oculto con `visibility`, fuente de emoji explícita y giro 2D (`scaleX`). En el iPhone antiguo, evitar en general giros 3D y trucos de color transparente con emojis.

## Pendiente o abierto

- Decidir el **regalo** (y, si se quiere, volver a poner pistas: ver «Estado (30-11-2026)»).
- Fotos: el usuario dijo que mandaría algunas (van en `privado/fotos/` y el campo `foto` del día).
