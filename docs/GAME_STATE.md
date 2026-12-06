# LETHAL MISSION: THE CORASSA COMPLEX — Estado del juego

Documento de referencia para retomar el desarrollo en futuras sesiones. Refleja el código de `main`
tras los PRs 1–8 más la zona 4 arcade (diciembre 2026). Todo el texto **dentro del juego** está en inglés; este documento
está en español.

> Si algo de aquí contradice al código, manda el código: `index.html` es la única fuente de verdad.

---

## 1. Qué es y cómo está hecho

- Homenaje original (no copia) a los clásicos de espías/plataformas de 8 bits.
- **Un único `index.html` autocontenido** (~380 kB, ~5.650 líneas). Doble clic y se juega. Sin imágenes ni archivos externos.
- Canvas 2D de 480×288 (HUD de 32 px + sala de 480×256), escalado con `image-rendering: pixelated`, más una capa CSS de scanlines CRT.
- Gráficos 100 % procedurales (`fillRect`, trazados). Personajes como "marionetas" con cinemática directa (`drawPuppet`, `POSE`).
- Audio: Web Audio (SFX sintetizados + música de fondo `Music`) y `speechSynthesis` para las voces.
- Dos estilos visuales: **MODERN** (por defecto, `GameEngine.modern = true`) y **CLASSIC**; tecla **V** alterna.
- Mundo generado con semilla (`mulberry32`) en cada partida: muebles, contenidos, trampas y robots cambian.

### Módulos principales (en orden aproximado dentro del script)
`DevCheat` · `Input` · `AudioManager` / `Music` · `Particles` · datos del mundo (`FURN_DEF`, `SHAFTS`, `CORRIDORS`, `Z2_LAYOUTS`…) ·
`WorldManager` (generación) · decorado por zona (`drawZone1Decor`, `drawZone2Decor`, `drawZone3Decor`, `renderModernBG`) ·
`Lift` / `CabinProto` · `TrapManager` · `RobotAI` · `PlayerController` · `ChessSystem` · `ProtocolScreen` · `SoundMon` ·
`ComputerTerminal` · `PocketComputer` · `CorridorScene` / `ShaftScene` · `SecuritySystem` (terminales de sala) · `GameEngine`.

### Constantes clave (arriba del script)
| Constante | Valor | Nota |
|---|---|---|
| `TIME_TOTAL` | 6 h | reloj global `TIME REMAINING: 06:00:00` |
| `TIME_SCALE` | **1** | modo desarrollo = tiempo real. **Para la versión final poner 5** |
| `PENALTY` | 600 s | −10 min por muerte |
| `FALL_DEATH` | 100 px | caída de más de un piso = muerte |
| `SEARCH_TIME` | 1.3 s | base; cada mueble tiene su propio tiempo |
| `DEV_CHEATS` | `true` | ver §9 |

---

## 2. Premisa (in-game, inglés)

Agent **Peter Swift** se infiltra en el complejo subterráneo del **Professor Michael Corassa**, que quiere
cancelar la mayor fiesta universitaria del año. Tiene **6 horas**; cada muerte cuesta **10 minutos**.
Objetivo: atravesar las zonas de seguridad, **completar las 30 salas** para obtener la **master password**,
entrar en la **Final Room 31** y acabar con Corassa.

- Voz de bienvenida (grave, `pitch` bajo): *"Hello, Mr. Swift, you are going to be trapped here forever."*
- Sala final: *"So, Mr. Swift, you reached my control room. You will never leave it alive!"*
- Victoria: *"Mission accomplished. The party will go on!"* · Game over: *"Game over, Mr. Swift. You are trapped here forever."*

> Nota: el spec original hablaba de un puzle de 36 piezas ("The Mona Luisa") y de una pistola (tecla F).
> **Nada de eso existe en el juego actual**: la progresión real es por llaves/contraseñas (ver §5).

---

## 3. Controles reales

| Tecla | Acción |
|---|---|
| A / D, ← / → | Correr (con inercia) |
| Shift + dirección | Andar de puntillas: seguro sobre los pinchos |
| Espacio | Salto acrobático / salto vertical para agarrarse a un saliente |
| W / ↑ | Ascensor arriba / registrar (mantener) / trepar / usar |
| S / ↓ | Ascensor abajo / descolgarse del borde / soltarse / escaleras |
| E / I | Pocket computer (inventario, llaves, mapa, notas) |
| Teclado + ratón | Escribir contraseñas en los ordenadores, mover piezas de ajedrez, pulsar el SoundMON |
| P / Esc | Pausa |
| M | Música on/off |
| V | Estilo visual MODERN / CLASSIC |

Movilidad: carrera con inercia, salto largo y voltereta, agarre automático de salientes (`HANGING`),
izado (`CLIMBING`), descolgarse con S, soltarse con S. Colgado de un saliente, los robots de esa planta no te ven.

---

## 4. Estructura del complejo

- **31 salas** en 5 zonas + sala final: `ZONE_OF(n)` → Z1 = 1–6, Z2 = 7–12, Z3 = 13–18, Z4 = 19–24, Z5 = 25–30, 31 = final.
- Cada sala: 4 niveles (suelo, L1, L2, L3), hueco de ascensor tubular central. Fosos electrificados en el suelo, trampas de pinchos, robots, muebles registrables.
- **Huecos de ascensor** `A1`–`A5` (uno por zona) conectan las salas por sus laterales (`SHAFTS`).
- **Pasillos** `P1`–`P4` (`CORRIDORS`) con ordenadores `C1`–`C4` y puertas `D1`–`D4`:
  - P1: A1 → C1/D1 → A2
  - P2: A2 → C2/D2 → A3 → C3/D3 → A4 → **VWT** (túnel de viento vertical) a P3
  - P3: A5 (abajo) ↔ VWT
  - P4: A5 → puerta de la sala 30 → C4/D4 → **puerta final de la sala 31**
- **Escaleras**: 5↔6 (L1), 11↔12 (L3), 13↔15 (L2).
- Salas "de razonamiento" (`REASONING`): **6** ajedrez, **12** protocolo, **18** SoundMON, **24** PillMan.

### Sala completada
Una sala cuenta como completada cuando **todos sus muebles están registrados** y, si es de razonamiento,
**su puzle está resuelto** (`WorldManager.isComplete`). Con **30/30** se emite la master password.

---

## 5. Progresión por zonas

### Zona 1 — Salas 1–6 · Archivos de espionaje de los 70 (ocre)
- Ambientación: papel pintado crema, tonos ocre (`ZONE1_PAL`). Cada sala tiene tema propio (`ZONE1_THEME`):
  1 `access` (directorio luminoso con mapa del sector), 2 `microfilm`, 3 `pneumatic` (tubos neumáticos),
  4 `strategy` (mapa mundial de estrategia), 5 `crypto`.
  ⚠️ Esta decoración solo se ve en estilo **CLASSIC**; en MODERN (por defecto) Z1 usa el fondo de piedra genérico.
- Objetivo: encontrar las **20 piezas de ajedrez** (4 por sala, salas 1–5).
- **Sala 6 — Chess Hall** (bajando escaleras L1 desde la 5): tablero en el que juegas blancas contra la máquina.
  Mate forzado: `...Bxf3  Qxh6+  ...Kg8  Qg7#`. **Movimiento incorrecto: −5 minutos** y el ejercicio se reinicia
  (voz: *"Wrong move, Mr. Swift."*).
- Recompensa: **KEY ONE = `JOSHUA`** → se introduce en **C1** (pasillo P1) para abrir **D1**.

### Zona 2 — Salas 7–12 · Laboratorio de ordenadores del profesor
- Ambientación (`ZONE2_PAL`, `ZONE2_THEME`): 7 Mainframe Hall, 8 Server Farm, 9 Tape Library, 10 Terminal Pool,
  11 Control Center, 12 Protocol Room. Decorado sobrio: como mucho un CRT o rack de pared por nivel, sin texto en el decorado.
  Muebles propios (`ZONE_FURN[2]`): terminales, mainframes, unidades de cinta perforada, server racks…
- Cada sala 7–11 es un **puzle de rutas con varios ascensores** (`Z2_LAYOUTS`): cabinas A/B/C que sirven solo parte
  de la sala, algunas saboteadas, y muros que parten plantas. El número suele estar en el sitio más difícil.
- Los **6 números del protocolo `4 8 15 16 23 42`** están escondidos directamente en muebles de las salas 7–11
  (una sala esconde dos), sin pistas de texto. El pocket computer los lista **en el orden encontrado**; el jugador
  debe deducir el orden correcto.
- **Sala 12 / terminal C2**: consola de 6 casillas.
  - Checksum: la suma debe ser 108; si no, consola bloqueada 60 s.
  - **4 intentos**. Tras el 4.º fallo: **voz femenina** anuncia el error y **toda la zona 2 se reinicia**
    (números re-escondidos, muebles y ascensores al estado inicial) con **15 minutos reales** para rehacerla;
    si se agotan, se reinicia otra vez.
  - Acierto: **voz de ordenador moderna (femenina)** confirma, **D2 se abre 60 segundos**: hay que llegar a la
    zona 3 o la puerta se vuelve a bloquear y hay que reintroducir la secuencia.
- Recompensa: **KEY TWO = `4 8 15 16 23 42`**.

### Zona 3 — Salas 13–18 · Salas de música
- Ambientación (`ZONE3_PAL`, `ZONE3_THEME`): 13 Conservatory, 14 Jazz Club, 15 Rock Hall, 16 Recording Studio,
  17 Hall of Fame. Solo piezas enmarcadas en la pared (como mucho una por nivel), siluetas estilizadas de épocas
  pasadas sin nombres reales; sin neones ni notas flotantes. Muebles propios (`ZONE_FURN[3]`): piano, jukebox,
  amplificador, batería, cajas de discos…
- Salas 13–17 esconden las **13 piezas del SoundMON** (`SMON_PARTS`): 4 pads de color (rojo, azul, amarillo, verde),
  **8 pilas** y **1 altavoz**.
- **Sala 18 — Acoustics Lab**: juego de memoria estilo Simon (original). **5 secuencias de 2, 4, 6, 8 y 10 notas**
  (`SMON_LEVELS`, máximo 10 por decisión de Adrián), se acelera tras la 5.ª y 9.ª nota, 4 s por pulsación.
  Un fallo reinicia esa secuencia con un patrón nuevo (*"Wrong note, Mr. Swift."*).
- Recompensa: **KEY THREE = `CAPUT DRACONIS`** → terminal **C3** abre **D3**.

### Zona 4 — Salas 19–24 · Sala de juegos (arcade)
- Ambientación (`ZONE4_PAL`, `ZONE4_THEME`, `drawZone4Decor`, visible en ambos estilos): 19 Pinball Alley, 20 Video Arcade,
  21 Snack Lounge, 22 High Score Hall, 23 Retro Corner. Pared violeta oscura con un tubo de neón por nivel; como mucho una pieza
  de pared por nivel (letrero de neón, póster de juego enmarcado o marcador de puntuaciones sin texto).
  Muebles propios (`ZONE_FURN[4]`): máquinas arcade genéricas (sin marca, pantalla variable), flippers (`PINBALL`),
  máquinas de gaseosas (`SODA`), sillones (`ARMCHAIR`), sofá, jukebox, máquina expendedora…
- Salas 19–23 esconden los **12 componentes de PillMan** (`PILL_PARTS`): la tarjeta del creador ("THE ARCADE INVENTOR", silueta
  genérica), la foto de la pantalla, la foto de la pizza sin una porción, el héroe PillMan, 4 pastillas de poder
  (roja, azul, negra, blanca) y 4 frutas (cereza, plátano, frutilla, manzana).
- **Sala 24 — Game Room**: máquina PillMan (`PillMan`, `PILLMAN_VIEW`). Sin las 12 piezas está "OUT OF ORDER".
  Juego original del género laberinto: laberinto propio de 23×25 (`PM_MAZE`), héroe cápsula roja/blanca que se abre para
  comer, 4 robots perseguidores con IA distinta (VOLT persigue, VENOM embosca 4 casillas por delante, CHROME merodea y se
  fija si estás cerca, RUST vigila la pastilla de poder más cercana a ti), modos dispersión/persecución, pastillas de colores
  que asustan a los robots 6 s, frutas de bonificación a los 50/110/170/230 puntos, READY!, 3 vidas, sonidos y jingle propios.
  **Ganar = limpiar el laberinto entero**. Perder las 3 vidas: *"Game over, Mr. Swift."* y se vuelve a empezar (sin penalización).
- Recompensa: **KEY FOUR = `SWORDFISH`** → terminal **C4** abre **D4**.
- **Nivel 2 opcional** (`PM_L2`): tras ganar el nivel 1 el jugador puede seguir. Robots más rápidos y más listos (menos dispersión,
  susto de 3,5 s). Cuando PillMan se ha comido 3 pastillas de poder, VOLT (el robot rosa) carga y lanza rayos cortos (4 casillas)
  en línea recta que matan a PillMan. Si pierde, puede reintentar el nivel 2. Si lo gana: **+1 hora** en el reloj de la misión,
  voz femenina de ordenador ("Level two completed. One extra hour... Proceed to zone five") y la máquina ya no admite más partidas.
- El laberinto de PillMan es propio (simple, bloques grandes, pasillos rectos). Adrián pidió el plano exacto del original y se le
  explicó que no se puede copiar por derechos de autor.
- Decisión de diseño: por derechos de autor no se recrea Pac-Man (ni su laberinto, ni el comecocos amarillo, ni los fantasmas
  con sus nombres/colores, ni la música). La tarjeta del creador no lleva cara ni nombre real.

### Zona 5 — Salas 25–30 · Sin ambientación propia todavía
- Paleta genérica. Sin puzle propio: hay que completar sus salas (registrar todos los muebles) para el 30/30.
- Se llega por el VWT (P2 → P3 → A5). La sala 30 se abre desde el pasillo P4.

### Final — Sala 31
- **MASTER PASSWORD = `JOB3:14`** (o `JOB314`), emitida al completar las 30 salas; se introduce en el panel de la puerta final (P4).
- Dentro: Corassa en su balcón con robots. Registrar/sobrecargar el **REACTOR** lanza la descarga que lo desintegra → **VICTORY**.

---

## 6. Sistemas transversales

- **Muebles registrables**: mantener W muestra la barra `SEARCHING…`. Contenidos posibles: pieza de ajedrez, número,
  pieza de SoundMON, fragmento, **+10 min** (`EMERGENCY CLOCK OVERRIDE`, 4 por partida), pista (`HINTS`), fusible de ascensor, o nada.
- **Ascensores saboteados** (zonas 1, 3, 4, 5: dos salas por zona al azar; la zona 2 los usa en sus rutas). Las 4 clases aparecen en cada partida:
  - *Fuse*: fusible escondido en un mueble del suelo o L1 → enchufarlo en la caja junto al hueco.
  - *Lever*: palanca en L1 manda la cabina arriba tras 7 s: hay que llegar a tiempo.
  - *Short cable*: la cabina para en L2; saltar desde el techo de la cabina al nivel superior.
  - *Gearbox*: un botón sube 2, otro baja 1; hay que bajar primero.
  Llegar arriba (o poner el fusible) lo repara para siempre.
- **Robots** (`RobotAI`, `ROBOT_INFO`): *patrol* (sentry), *follower* (hunter, visión frontal de 30 px), *zapper*
  (descarga a corta distancia), *drone* (vuela, no atraviesa suelos). Colgado de un saliente no te alcanzan.
- **Terminal de sala** (`SecuritySystem`): un código "snooze" por zona desactiva los robots de la sala 20 s.
- **Detectores de movimiento** en 6 salas al azar: si te detectan sueltan **gas letal** (8 s); se apagan con un
  interruptor de pared vigilado por un robot y se rearman a los 20 s.
- **Pocket computer** (E/I): pestañas ROOMS, CHESS, KEY 1–4, MASTER; mapa con C/D/VWT, notas y fragmentos.

---

## 7. Muertes y penalización

- Tipos: pinchos (empalado + sangre pixelada), robot (electrocución, silueta en negativo/esqueleto, cenizas),
  foso electrificado, gas, caída fatal.
- Secuencia: animación (~2.3 s) → `PENALTY: -10 MINUTES` con alarma → reaparición en la **entrada de la sala**.
- Si el tiempo llega a 0 → GAME OVER.
- **Grito de caída**: sintetizado por formantes con "crujido" digital de 8 bits; **1,0 s** en muerte y **1,2 s** en caída
  (`deathScream`, `scream`). Se pre-renderiza y se corta al aterrizar.

---

## 8. Voces

- Profesor / sistema: `speechSynthesis` en-US, grave y pausada (`AudioManager.speak`).
- Zona 2: voz **femenina** (`announce`) para fallos/reinicio y voz **de ordenador moderna** (`speakComputer`, con
  campanilla de dos notas) para el acierto.

---

## 9. Trucos de desarrollo (DEV CHEATS)

Solo para el periodo de desarrollo. Se escriben durante la partida:

| Truco | Efecto |
|---|---|
| `peter` | 40 s: reloj congelado, sin penalización por muerte, y la terminal de sala siempre desactiva robots. Volver a escribirlo lo apaga |
| `zz1` … `zz5` | Saltar a la primera sala de esa zona (1, 7, 13, 19, 25) |
| `t1` / `t2` / `t3` / `t4` | Saltar a la sala 6 / 12 / 18 / 24 con todo lo necesario (20 piezas / 6 números / SoundMON sin piezas / PillMan sin piezas) |
| `robots` | Apaga robots, trampas de pinchos y fosos electrificados hasta volver a escribirlo |

**Interruptor único**: `const DEV_CHEATS = true;` (cerca de la línea 147). Ponerlo a `false` desactiva todo.
Para limpiarlo del todo antes de publicar, borrar el bloque `DevCheat` y cada línea marcada `// DEV_CHEAT`.

---

## 10. Pendiente / ideas

- **Ambientación de la zona 5** (aún genérica). Regla de Adrián: cada zona tiene un look propio compartido por todas sus salas.
- Puzle propio para la zona 5 (ahora solo "completar salas").
- Que la decoración de la zona 1 se vea también en estilo MODERN (hoy solo en CLASSIC).
- Antes de publicar: `TIME_SCALE = 5`, `DEV_CHEATS = false` (o quitar el código de trucos).

## 11. Dónde está cada cosa

- Repo: `tradrian/lethal-mission-the-corassa-complex`, rama `main` = versión actual.
- Copia jugable en los archivos del proyecto: `game/index.html`. Las carpetas `game/<nombre>/` son versiones intermedias de cada PR.
