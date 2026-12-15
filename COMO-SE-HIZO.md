# 🛠️ Cómo se hizo OpenArena para PortMaster

Port de **Smok**, probado en una **Anbernic RG40XX H** (Allwinner H700,
Mali-G31 MP2, 1 GB RAM, Knulli, panel 640×480) a **58-60 fps** contra
bots. Este documento cuenta todo el proceso: qué se compiló, con qué,
qué falló en hardware real, cómo se cazó cada fallo y cómo se
empaquetó. El diario técnico con hashes de cada versión está en
[BUILD.md](BUILD.md) y los parches fuente en [`patches/`](patches/).

## 🎮 Qué es OpenArena (y qué no es)

OpenArena 0.8.8 es un FPS de arena **libre e independiente** construido
sobre el motor **ioquake3** (el motor de Quake 3 que id Software liberó
bajo GPL). No es un clon ni un mod de Quake 3: usa su motor abierto,
pero los mapas, modelos, armas, sonidos y música son propios del equipo
de OpenArena y también GPL. Por eso el juego completo va incluido en el
paquete, sin descargar datos al instalar y sin necesitar Quake 3.

La arquitectura importa para entender el port, porque son tres capas:

| Capa | Qué es | De dónde salió en este port |
|---|---|---|
| **Motor** | ioquake3: cliente, servidor dedicado, renderer | Compilado por nosotros, nativo aarch64 |
| **Gamecode** | Lógica del juego (armas, bots, menús) en QVM o `.so` nativos | QVM oficiales dentro de los pk3 + módulos nativos aarch64 de Debian |
| **Datos** | Mapas, modelos, texturas, sonidos en `.pk3` | Zip oficial 0.8.8, intactos |

El juego está **en inglés**. Hay un `zzz-espanol.pk3` propio que
redibuja los botones principales del menú (JUGAR, PARTIDA, ATRAS…),
pero los textos internos del UI QVM siguen en inglés: traducirlos de
verdad exigiría recompilar el gamecode de OpenArena, y no se vende como
«juego en español» porque no lo es.

El **online por Wi-Fi no está probado en hardware** todavía. Lo probado
y publicado es partidas contra bots sin conexión.

## 🔍 Antes de compilar: ¿ya existía? ¿se puede compartir?

- **PortMaster:** buscado el 2026-12-14 en el catálogo público de
  portmaster.games y por buscador, sin resultados para OpenArena. Con
  más de 1.500 ports en el catálogo, la ausencia es muy probable, no
  absoluta: antes de publicar conviene rebuscarlo en la app de la
  consola.
- **Licencia, código y assets por separado:** motor y gamecode
  GPL-2.0-or-later; assets GPL en general (algún asset suelto GPLv2 a
  secas, según el copyright de Debian). Consecuencia práctica: a
  diferencia de otros ports donde los datos solo pueden viajar dentro
  del paquete oficial, aquí **el juego completo se puede redistribuir**
  manteniendo `COPYING` + `CREDITS`, que van en `openarena/licenses/`.
- **Viabilidad en la H700:** el README oficial pide Pentium II 233 MHz,
  64 MB RAM y OpenGL de 16 MB. CPU y RAM sobran; el riesgo real era la
  traducción de OpenGL de escritorio a GLES en la Mali-G31, y eso es
  exactamente donde se peleó el port (ver fallos v1-v4).

## 📦 Los datos: zip oficial 0.8.8 intacto

La web oficial respondía con error de MySQL el día de la descarga, así
que se usó el mirror histórico del proyecto en tuxfamily, verificado
por tamaño y hashes contra referencias independientes (distinfo de
OpenBSD ports y SHA1 publicado):

- `openarena-0.8.8.zip`: 425.189.255 bytes,
  MD5 `9f353d96d7889c377349d692c3905e5b`,
  SHA256 `5a8faf7f5b51f351b0a1618c06b6b98a5f1a6758f1d39818de2c87df2a0bac4a`.
- Del zip se quedaron los **9 pk3 de `baseoa/` intactos** (391 MiB).
  Fuera: binarios Windows/Linux x86/macOS, `missionpack/` y docs salvo
  licencias.
- Los pk3 son zip que el motor fusiona en un sistema de ficheros
  virtual; a igual ruta gana el pk3 alfabéticamente posterior, así que
  los `pak6-patch*` pisan a los `pak0…pak5`. El VFS resultante:
  **72 mapas `.bsp`, 71 ficheros `.aas` de navegación de bots,
  58 arenas jugables, 33 bots y 20 modelos** de jugador.
- No se recortaron ni recomprimieron los pk3: mantenerlos intactos
  conserva la compatibilidad *pure* con servidores y mods. Un recorte
  futuro a 180-230 MiB deduplicando el VFS y bajando texturas de más de
  256 px es posible, pero no se hizo antes de medir fps en hardware, y
  midiendo 58-60 fps no hizo falta.

## 🔧 El motor: ioquake3 compilado nativo en un ARM

### Fuentes y versiones exactas

- **Motor:** ioquake3 de `github.com/ioquake/ioq3`, commit
  `52088b9eae247d8e321c8dc1fb49a879652854f9` (2026-11-04). Se eligió el
  ioquake3 actual y no el fork histórico de OpenArena: SDL2 moderno
  (KMSDRM sin X11), renderer GL1 clásico y OpenAL con carga dinámica.
- **Gamecode nativo:** módulos `cgameaarch64.so`, `qagameaarch64.so` y
  `uiaarch64.so` del paquete Debian `openarena 0.8.8+dfsg-7`, junto a
  los QVM oficiales que ya viven dentro de los pk3 como respaldo.
- **Datos:** OpenArena 0.8.8 oficial, arriba.

### Dónde y cómo se compiló

La compilación se hizo **nativa aarch64 en un servidor ARM**
(Ubuntu 22.04, 2 vCPU), no cruzada desde x86. Ventajas buscadas:

1. El binario enlaza contra la glibc 2.35 de Ubuntu 22.04, más antigua
   que la del firmware de la consola: el requisito máximo resultante
   es **GLIBC 2.34** en el cliente y 2.29 en el renderer, así que
   arranca en Knulli/ROCKNIX sin sorpresas de símbolos.
2. Se puede ejecutar lo compilado en la misma máquina para probar el
   servidor dedicado con bots antes de tocar la consola.
3. Nada se instaló en el sistema del servidor: CMake 3.28.3 en espacio
   de usuario (Ubuntu 22.04 trae 3.22 y ioq3 pide ≥3.25) y sysroot SDL2
   propio. GCC 11.4 del sistema.

Opciones de CMake y el porqué de cada una:

```bash
cmake -S ioq3-src -B build-aarch64 -DCMAKE_BUILD_TYPE=Release \
  -DBUILD_CLIENT=ON -DBUILD_SERVER=ON \
  -DBUILD_RENDERER_GL1=ON -DBUILD_RENDERER_GL2=OFF \
  -DBUILD_GAME_LIBRARIES=ON -DBUILD_GAME_QVMS=ON \
  -DUSE_OPENAL=ON -DUSE_OPENAL_DLOPEN=ON \
  -DUSE_HTTP=OFF -DUSE_VOIP=OFF -DUSE_MUMBLE=OFF -DUSE_FREETYPE=OFF \
  -DUSE_CODEC_VORBIS=ON -DUSE_CODEC_OPUS=OFF \
  -DUSE_INTERNAL_LIBS=ON -DUSE_INTERNAL_SDL=OFF
cmake --build build-aarch64 -j2
```

Con flags de compilación `-O2 -mcpu=cortex-a53` (el núcleo exacto del
H700) y `-j2` para no saturar un servidor ARM modesto.

- **Renderer GL1 sí, GL2 no.** El renderer clásico es OpenGL fijo 1.x,
  el camino corto a gl4es → GLES 1.1 en la Mali-G31 y el que mejor
  rinde a 640×480. El GL2 con shaders GLSL se descartó para este
  hardware. El renderer va como `renderer_opengl1.so` cargado por
  dlopen (`+set cl_renderer opengl1` en el lanzador), que es lo que
  permitió recompilar **solo el renderer** en los arreglos v3, v4 y v7
  y entregar parches pequeños en vez del paquete entero.
- **Sin X11.** ioquake3 con SDL2 no enlaza X11 por sí mismo; en la
  consola se usa la **SDL2 del firmware** (driver `mali`/KMSDRM), como
  en el resto de ports del taller. La SDL2 de Ubuntu solo sirvió para
  enlazar y headers: empaquetarla arrastraría X11/Wayland/Pulse y una
  glibc más nueva.
- **OpenAL por dlopen** (`USE_OPENAL_DLOPEN=ON`): el motor busca
  `libopenal.so.1` al arrancar y si no está cae a otro mezclador en vez
  de no arrancar. La cadena empaquetada es solo esa:
  `libopenal.so.1`, `libsndio.so.7`, `libasound.so.2`, `libbsd.so.0`,
  `libmd.so.0`, dereferenciadas (ver empaquetado).
- **Códecs y extras fuera:** vorbis interno sí (música y efectos `.ogg`
  de OpenArena); opus, VOIP, mumble y HTTP/curl fuera: menos
  superficie, menos RAM, y el objetivo era bots offline.
  jpeg/zlib internos para no depender de librerías del firmware.
- **Servidor dedicado también compilado** (`openarena-ded.aarch64`,
  700 KB): cuesta poco, sirve para probar bots sin pantalla y para
  partidas locales en red.
- **QVM y librerías nativas, ambas:** el gamecode puede correr como
  bytecode QVM (portable, es lo que usan los mods) o como `.so` nativo
  aarch64. Van las dos vías en el paquete.

Resultado, verificado con `file`/`readelf`:

| Binario | Tamaño | DT_NEEDED |
|---|---:|---|
| `openarena.aarch64` (cliente) | 1,2 MB | SDL2, libm, libc |
| `renderer_opengl1.so` | 660 KB | SDL2, libm, libc |
| `openarena-ded.aarch64` | 700 KB | libc, libm |

Que el cliente solo necesite SDL2/libm/libc del firmware es la clave de
que el paquete sea portable entre firmwares: todo lo demás o va dentro
(gl4es, OpenAL) o lo carga el motor por dlopen.

## 🎨 Gráficos: gl4es sobre la Mali-G31

La Mali-G31 habla GLES, no OpenGL de escritorio. El puente es **gl4es**
(traducción OpenGL → GLES), reutilizado del port de AssaultCube donde ya
estaba probado en esta misma consola:

- `gl4es.aarch64/libGL.so.1` (1,7 MB) + `libEGL.so.1` (66 KB), una sola
  copia de cada uno. Esto es importante: si gl4es aparece bajo dos
  nombres (`libGL.so.1` y `libOpenGL.so.0`), el loader lo carga dos
  veces, sus constructores corren dos veces y el proceso muere antes de
  `main`. El lanzador incluso borra restos de instalaciones anteriores.
- El lanzador hace `source` del helper libgl de PortMaster
  (`libgl_<firmware>.txt`), que decide el entorno EGL/GLES del firmware;
  sin él, gl4es puede segfaultear en su constructor.
- SDL debe crear el contexto con los drivers de gl4es, no con el
  EGL/GLES del firmware:
  `SDL_VIDEO_GL_DRIVER=.../gl4es.aarch64/libGL.so.1` y
  `SDL_VIDEO_EGL_DRIVER=.../gl4es.aarch64/libEGL.so.1`.
- Entorno gl4es: `LIBGL_ES=1` (backend GLES 1.1, el del renderer fijo
  de ioquake3), `LIBGL_VSYNC=1`, `LIBGL_BATCH=1` (agrupa dibujos
  pequeños), `LIBGL_NOERROR=1`, `LIBGL_FASTMATH=1`. El banner de gl4es
  queda en `log.txt` como prueba de qué backend entró de verdad.
- `unset SDL_NOMOUSE`: PortMaster lo pone a 1 y mataría el cursor de
  los menús, que aquí es el stick derecho.

Rendimiento por cvars en `baseoa/autoexec.cfg`, pensado para 640×480 y
1 GB: `r_picmip 1` (texturas a mitad), `r_texturebits 16`,
`r_vertexLight 1` (luz por vértice en vez de lightmap),
`r_dynamiclight 0`, `r_flares 0`, `cg_shadows 0`, `r_subdivisions 12`
(curvas más simples), `r_lodBias 1`, sin casquillos ni gibs,
`com_maxfps 60` con vsync. Memoria fijada en el lanzador antes de
arrancar, porque en el autoexec llegaría tarde:
`com_hunkMegs 128`, `com_zoneMegs 32`, `com_soundMegs 16`.
Resolución forzada a 640×480 con `r_mode -1` + `r_customwidth/height`
(editable con `OA_WIDTH`/`OA_HEIGHT`), para no quedar atrapado en una
resolución que el panel no tiene.

## 🔊 Audio: sondear, no adivinar

Lección aprendida en otros ports del taller: elegir una ruta de audio a
ciegas deja el juego mudo o lo tumba, porque cada firmware trae drivers
distintos y una `libasound` empaquetada puede leer la configuración
PipeWire del firmware buscando plugins donde no están.

El lanzador sondea qué hay de verdad y configura OpenAL
(`ALSOFT_DRIVERS`) en capas: **PulseAudio → PipeWire → ALSA** (con
`ALSA_PLUGIN_DIR` apuntando al plugin PipeWire del firmware si existe)
→ `null` como último recurso, que nunca tumba el juego. La ruta elegida
queda escrita en `log.txt`. Se puede forzar con
`OA_AUDIO=auto|pulse|pipewire|alsa|null` en `OpenArena.sh`.

## 🎮 Controles: la cadena completa, botón a botón

ioquake3 trae joystick SDL nativo, pero se usa **gptokeyb** (el mapeador
de PortMaster) por dos razones: da el mismo comportamiento ya probado
en AssaultCube y, sobre todo, el stick derecho mueve el **cursor de
ratón en los menús**, cosa que el joystick nativo no hace. El joystick
nativo queda desactivado (`in_joystick 0`) para no duplicar ejes.

La cadena es: botón físico → gptokeyb (`openarena/openarena.gptk`) →
tecla/ratón → bind en `baseoa/autoexec.cfg` → acción del juego.

| Botón | gptokeyb envía | Bind | Acción |
|---|---|---|---|
| Stick izquierdo | W A S D | `+forward/+moveleft/+back/+moveright` | Moverse |
| Stick derecho | Ratón | `in_mouse 1` | Apuntar / cursor en menús |
| RT (R2) | Clic izquierdo | `+attack` | Disparar (clic en menús) |
| LT (L2) | Space | `+moveup` | Saltar |
| A | Enter | `+moveup` | Confirmar en menús / saltar en partida |
| B | Esc | `togglemenu` | Atrás en menús / pausa en partida |
| X / Y | `]` / `[` | `weapnext` / `weapprev` | Arma siguiente / anterior |
| L1 | C | `+movedown` | Agacharse |
| R1 | Z | `+zoom` | Zoom (`cg_zoomfov 40`) |
| L3 | Shift | `+speed` | Andar con precisión (`cl_run 1`) |
| R3 | End | `centerview` | Centrar vista |
| Select | Tab | toggle `oa_scores` | Marcador on/off |
| Start | Esc | `togglemenu` | Menú / pausa |
| Cruceta | Flechas | armas 5/3/7/6 | Navegar menús / armas directas |
| Select+Start | — | atajo PortMaster | Salir del port |

Detalles que costaron una iteración cada uno:

- **A/B por rótulo, no por posición.** gptokeyb nombra los botones por
  posición (`a` = sur = rótulo **B** en la consola, `b` = este = rótulo
  **A**), así que el mapeo va cruzado a propósito en el `.gptk`
  (`a = esc`, `b = enter`). Sin cruzar, aceptar era B y atrás era A,
  como se vio en hardware antes de la v1.0.
- **El mismo botón confirma y salta.** En los menús ioquake3 confirma
  con Enter y vuelve con Esc; en partida Enter no tiene bind por
  defecto, así que se bindeó a `+moveup`. A confirma en el menú y salta
  en partida sin cambiar de capa, y Esc es atrás y pausa a la vez.
- **Select marcador como toggle.** Con `+scores` a secas el marcador
  desaparecía al soltar el botón. Ahora un `vstr` alterna
  `+scores`/`-scores`: pulsar lo deja puesto, pulsar otra vez lo quita.
- **Sensibilidad en un solo sitio.** La mira viene a
  `seta sensitivity "4.5"` en `baseoa/autoexec.cfg` (en hardware, 3.0
  iba lenta). Rango orientativo 3.5-6.0, cada uno a su gusto.
  `mouse_scale = 2560` en el `.gptk` no se toca: se multiplicaría con
  `sensitivity` y la mira se volvería loca. `m_pitch/m_yaw 0.022`,
  sin aceleración de ratón, FOV 90 y mira grande (a 640×480 la de serie
  se pierde).

## 🚀 El lanzador: defensivo por diseño

`OpenArena.sh` no es un `exec` pelado; lleva las lecciones de todos los
ports anteriores del taller:

- **Localiza el juego a la defensiva:** Knulli pasa un `$directory`
  relativo y PortMaster aplana la carpeta al instalar, así que prueba
  todas las ubicaciones plausibles buscando el binario, en orden.
- **Abre `log.txt` antes de cualquier salida temprana**, directo sin
  `tee` (con process-substitution se perdía la cola del log justo al
  segfaultear). El log lleva rutas candidatas, pk3 encontrados, ruta de
  audio, entorno gl4es, `ldd` del binario y código de salida: con ese
  fichero se diagnosticaron todos los fallos v1-v7 sin adivinar.
- **Guardados dentro del port:** `HOME` propio y `fs_homepath` a
  `openarena/home/`, con `q3config.cfg` sembrado solo la primera vez
  (los cambios de menú no se pisan). Lo que manda en cada arranque es
  `baseoa/autoexec.cfg` y los `+set` de vídeo del lanzador.
- **Autorreparación de librerías:** si un `.so` empaquetado es diminuto
  (un symlink aplanado a texto al copiar), lo repara desde la librería
  real; y borra copias duplicadas de gl4es de instalaciones anteriores.
- **Gobernador de CPU a `performance`** mientras se juega (best effort)
  y limpieza de gptokeyb al salir.

## 🐛 La historia real: de no arrancar a 60 fps (v1 → v1.0)

Esto es lo que de verdad pasó, versión a versión, con logs de hardware.
Cada arreglo que se pudo entregar como **parche pequeño** se entregó
así, para no resubir 412 MB a la consola por un cambio de configuración.

### v1-v2: EGL Mali abortaba recreando contextos

La v1 inicializaba gl4es bien, pero luego el renderer recreaba ventana
y contexto y el EGL de Mali abortaba: `close_fd`, señal 6, exit 2.
Leyendo `sdl_glimp.c`: en fullscreen, ioquake3 pide un modo de pantalla
según `r_colorbits` (16 → RGB565) y, si el driver fbdev de Mali lo
rechaza, su bucle de modos **reintenta creando ventana y contexto sin
destruir el anterior**, hasta 16 veces. Recrear superficies EGL es
justo lo que el driver Mali fbdev no perdona.

La v2 intentó arreglarlo sin recompilar (ventana borderless 640×480,
color automático, sin MSAA). Resultado en hardware:
`SDL_CreateWindow failed: mali-fbdev: Can't create EGL window surface`.
La causa estaba en el código: ioquake3 crea la ventana con
`SDL_WINDOW_HIDDEN`, y **Mali fbdev no puede crear superficie EGL para
una ventana oculta** en modo borderless.

### v3: parche 0001, un solo contexto

Primer parche fuente
([`patches/0001-mali-sdl-single-context.patch`](patches/0001-mali-sdl-single-context.patch)),
solo recompilando el renderer en el ARM:

- Ventana visible (fuera `SDL_WINDOW_HIDDEN`).
- `SDL_WINDOW_FULLSCREEN_DESKTOP` nativo, sin cambio de modo.
- Atributos fijos RGBA8888 / depth 16 / stencil 8 / sin MSAA,
  ignorando valores viejos de configuración.
- **Un solo intento** de ventana/contexto: si falla, sale limpio con el
  error SDL exacto en el log, sin recrear EGL.

En hardware siguió fallando al crear la ventana, antes incluso del
banner de gl4es. Pero ya fallaba limpio y con el error exacto: eso
acotó el problema a la **combinación de atributos** que se pedía.

### v4: parche 0002, la receta SDL de AssaultCube

Comparación con los ports que sí arrancaban en la misma consola:
AssaultCube crea `OPENGL|RESIZABLE|FULLSCREEN_DESKTOP`, resetea los
atributos GL y pide solo depth 16 / stencil 0 / sin MSAA / doble
buffer, **sin RGBA explícito y sin perfil ni versión de contexto**.
OpenArena v3 pedía RGBA8888 + depth 16 + stencil 8 + contexto 1.1, y
ese combo es el que Mali fbdev rechaza al elegir configuración EGL.

El parche
([`patches/0002-mali-sdl-assaultcube-recipe.patch`](patches/0002-mali-sdl-assaultcube-recipe.patch))
aplica la receta exacta: `SDL_GL_ResetAttributes()`, solo
depth16/stencil0/MSAA0/double-buffer, sin atributos de perfil/versión,
un solo intento, sin safe-mode ni fallback que recree EGL, y una línea
de log con la receta usada.

**Veredicto en hardware:** «funciona, muy buenos gráficos y va fluido»,
mejor que Quake según el probador. Único pero: la mira iba lenta.

### v5: sensibilidad 4.5, solo configuración

`seta sensitivity "4.5"` en `baseoa/autoexec.cfg`, documentado en el
propio autoexec, el README, el lanzador y el `.gptk` dónde ajustarla y
qué no tocar. Sin recompilar: binarios idénticos a v4, diff de entradas
de solo 4 ficheros de texto.

### v6: mods totales con `OA_MOD`

El lanzador ganó `OA_MOD`: vacío por defecto (arranque idéntico a v5,
sin `fs_game`); con el nombre de una carpeta hermana de `baseoa/` con
`.pk3`, pasa `+set fs_game <carpeta>` y la config del mod vive en
`home/<mod>/`. Nombre inválido, carpeta reservada del port o carpeta
ausente/vacía: aviso en `log.txt` y juego normal, nunca sin arrancar.
Probado con OAX Beta 52 en el servidor ARM (ver pruebas) y con 6 casos
de lógica del lanzador con binario stub.

### v7: estela en el cielo y aviso rojo, parche 0003

En vídeo de hardware: al mirar al cielo en un mapa concreto aparecía
una estela blanca/amarilla clásica *hall of mirrors*, a 58-60 fps, y un
aviso rojo `WARNING: no shader for surface ... in skin
models/players/tony/upper_default.skin`.

- **Estela:** ioquake3 solo limpia el buffer de profundidad cada frame,
  dando por hecho que el cielo pinta el resto. En ese mapa, el shader
  del cielo no pinta su zona a través de gl4es/Mali, y sin limpieza de
  color esa zona muestra el frame anterior arrastrando. Arreglo en el
  renderer
  ([`patches/0003-mali-sky-colour-clear.patch`](patches/0003-mali-sky-colour-clear.patch)):
  en `RB_BeginDrawingView`, limpiar también el color (negro) cada
  frame. El cielo válido se dibuja encima igual que antes; donde no
  pinta, negro limpio en vez de estela. En GPU de tiles limpiar es casi
  gratis. No hizo falta `r_fastsky 1` (cielo plano feo) ni quitar
  `LIBGL_BATCH`. Solo se recompiló `renderer_opengl1.so`.
- **Aviso rojo:** no era dato roto. Es un `PRINT_DEVELOPER` de
  `tr_mesh.c` que solo se ve con `developer 1`, y el lanzador lo ponía
  para diagnóstico. La skin oficial de Tony solo define `u_body`. La v7
  pone `developer 0` y el aviso desaparece.

**Veredicto en hardware:** cielo perfecto, sin aviso.

### v1.0: controles finos y publicación

- A/B cruzados en el `.gptk` (rótulo A confirma/salta, B atrás/pausa).
- Select marcador como toggle que aguanta.
- Contador de fps de gl4es fuera en la versión pública.
- Paquete completo, parche desde v7, mod OAX aparte, post y repo.

## 🧩 Mods: dos niveles, no mezclarlos

**Mapas, modelos y packs de texturas (`.pk3` sueltos):** se copian a
`openarena/baseoa/` o a `openarena/home/baseoa/` (esta última sobrevive
a reinstalar si no se borra `home/`) y aparecen en los menús al
arrancar, sin tocar nada más.

**Mods totales (gameplay nuevo):** van en su propia carpeta, hermana de
`baseoa/`, es decir `openarena/<mod>/` con sus `.pk3` dentro. Se activan
editando `OpenArena.sh`: `OA_MOD=${OA_MOD:-oaxB52}` por ejemplo. Vacío =
juego normal. Si la carpeta no existe o no tiene `.pk3`, el lanzador
avisa en `log.txt` y arranca el juego normal. La config del mod se
guarda en `openarena/home/<mod>/` y los binds/sensibilidad de
`baseoa/autoexec.cfg` se siguen usando si el mod no trae su propio
`autoexec.cfg`. Guía completa en `openarena/MODS.txt` dentro del paquete.

El ejemplo probado es **OAX Beta 52** (el gamecode de la comunidad de
OpenArena), como paquete aparte `openarena-mod-oaxB52.zip` (483 KB):
pesa poco porque es solo código QVM que cambia reglas, armas, bots y
modos usando los recursos del juego base, sin mapas ni modelos nuevos.
Compatibilidad: solo mods con código QVM (la mayoría); los que traigan
binarios nativos de PC (`.dll`/`.so` x86) no cargan en aarch64. Y ojo
con la licencia si se comparte un pack: mucho contenido de Quake 3 no es
libre; para uso personal no hay problema. `cl_allowDownload` va
desactivado a propósito: nada de descargar pk3 de servidores sin avisar.

## 📦 Empaquetado: determinista y auditado

El paquete se ensambla con scripts (`assemble.py` + `package.py` en el
taller) y pasa estas puertas antes de entregar nada:

- **Zip determinista:** orden de entradas fijo, fechas fijas
  (2026-12-14) y permisos normalizados. Reempaquetar da el mismo MD5;
  si el MD5 cambia, algo cambió de verdad.
- **Validador de autoinstall** que reproduce las reglas del instalador
  de PortMaster. La lección cara del taller: el campo `version` de
  `port.json` es la versión de esquema de PortMaster, **máximo 4**, no
  la versión del paquete; un valor mayor hace que el autoinstall falle
  sin extraer nada. Aquí `version: 4` fijo y la versión va en el nombre
  del zip.
- **Auditoría DT_NEEDED de todos los ELF** del paquete (cliente,
  renderer, dedicado, módulos, librerías): ninguna dependencia puede
  faltar entre lo empaquetado y lo que el firmware garantiza
  (SDL2/libc/libm y compañía).
- **Sin symlinks ni `.so` diminutos:** las librerías empaquetadas van
  dereferenciadas y se comprueba que cada `.so` es un ELF real de más
  de 10 KB. Un symlink aplanado a fichero de texto al copiar es un
  fallo clásico que solo aparece en la consola.
- **Portada 640×480** compuesta con levelshot y logo oficiales GPL, y
  captura, con los nombres que `port.json`/`gameinfo.xml` referencian.
- **Diff de entradas contra la versión anterior** en cada entrega:
  así se demostró, por ejemplo, que v5 solo tocaba configuración y que
  v6 solo tocaba lanzador, README y `MODS.txt`.

Paquete v1.0: `openarena-portmaster-v1.0.zip`, 412.491.550 bytes,
39 entradas, MD5 `ea89fff491396498f04a051ccbf5bd8f`,
SHA256 `5e73315536cb941519bf890a1898b90d770a7d97cfbecd46046f498436825091`.
Parche desde v7: `openarena-parche-v1.0.zip`,
MD5 `7586e90b76a0e409d75873c17e6db370`.
Mod aparte: `openarena-mod-oaxB52.zip`,
MD5 `e445ce8c06a583a64cb482540207a60f`.

Estructura del paquete instalado:

```text
ports/
├── OpenArena.sh              lanzador (audio, gl4es, OA_MOD, log)
├── cover.png / screenshot.png portada y captura para la biblioteca
├── port.json / gameinfo.xml  metadatos PortMaster (version 4)
└── openarena/
    ├── openarena.aarch64     cliente ioquake3
    ├── openarena-ded.aarch64 servidor dedicado
    ├── renderer_opengl1.so   renderer GL1 (parches 0001-0003)
    ├── openarena.gptk        mapeo del mando (gptokeyb)
    ├── MODS.txt              guía de mods
    ├── baseoa/               9 pk3 oficiales + zzz-espanol.pk3
    │   ├── autoexec.cfg      binds, mira 4.5, rendimiento H700
    │   └── *aarch64.so       gamecode nativo (QVM en los pk3)
    ├── gl4es.aarch64/        libGL.so.1 + libEGL.so.1 (una copia)
    ├── libs.aarch64/         cadena OpenAL dereferenciada
    ├── config-seed/          q3config.cfg inicial (solo 1ª vez)
    ├── licenses/             COPYING, CREDITS, copyrights
    └── home/                 config y guardados (se crea al jugar)
```

## 🧪 Pruebas: qué probó cada capa y qué no

- **Local (taller):** validador de autoinstall, auditoría DT_NEEDED y de
  símbolos, `bash -n` del lanzador, determinismo del zip (mismo MD5 al
  reempaquetar), diff de entradas entre versiones, y la lógica de
  `OA_MOD` con binario stub en 6 casos (vacío, válido, inexistente,
  `../evil`, carpeta reservada, nombre con espacio).
- **Servidor ARM (mismo binario aarch64):** compilación nativa y
  servidor dedicado con el mapa `oa_dm1` y bots Sarge y Penguin: AAS
  cargado, 33 bots y 58 arenas parseados, bots conectados recogiendo
  armas y matándose, salida limpia. Con OAX: `oax.pk3` entra en el
  search path antes que `baseoa`, `qagame.qvm` cargado desde el mod,
  bots en partida. Ojo, una primera pasada corrió sin descomprimir el
  mod (el servidor no tenía `unzip`) y cargó el QVM de `baseoa`: se
  repitió y se verificó la procedencia del QVM en el log. El cliente
  gráfico no renderizó en el servidor (Xvfb sin xkbcomp y SDL de prueba
  sin X11): eso no prueba ni refuta nada del paquete, solo que el GUI
  se prueba en hardware.
- **Hardware RG40XX H (lo que solo la consola puede decir):**
  autoinstall, arranque KMSDRM/gl4es/Mali, fps (58-60), mando físico
  con rótulos A/B, cielo tras el parche 0003, aviso de skin fuera,
  mira a 4.5. Cada fallo v1-v7 salió de un `log.txt` o un vídeo de la
  consola, y cada arreglo se confirmó en la consola antes de darlo por
  bueno.

**Sin probar todavía, dicho claro:** online por Wi-Fi desde la consola,
cliente gráfico con mod total y mando en hardware, y audio en otros
firmwares que no sean Knulli. Feedback bienvenido en esos tres frentes.

## 📚 Fuentes y créditos

- OpenArena: https://openarena.ws/ — equipo de OpenArena, datos y
  gamecode GPL.
- ioquake3: https://github.com/ioquake/ioq3 — motor, commit citado.
- gl4es: traducción OpenGL → GLES, reutilizado del port de AssaultCube
  del mismo taller.
- OAX Beta 52: gamecode de la comunidad, paquete de mods aparte.
- PortMaster y gptokeyb: instalador, helper libgl y mapeador de mando.

Port de Smok, hecho para aprender y compartir con amigos. 🏟️
