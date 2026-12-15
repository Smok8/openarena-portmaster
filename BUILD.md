# OpenArena → PortMaster: diario técnico (Smok)

> Diario histórico por versión, de la POC v1 a la v1.0. El estado
> actual y la instalación están en [README.md](README.md) y el
> proceso completo en [COMO-SE-HIZO.md](COMO-SE-HIZO.md).

Objetivo: RG40XX H (H700, Mali-G31, 1 GB, Knulli, 640×480), twin-stick,
bots offline. No publicado; POC para prueba en hardware real.

## Verificación previa
- PortMaster: sin resultados `site:portmaster.games OpenArena` el
  2026-12-14 y sin port en el catálogo público consultado (detalle en
  `data/NOTES.md`). Re-buscar en la app de la consola antes de publicar.
- Licencia: código y assets GPL-2.0-or-later (algún asset GPLv2 a secas,
  ver copyright Debian). Paquete completo redistribuible con COPYING/CREDITS.
- Datos oficiales 0.8.8: `openarena-0.8.8.zip` 425.189.255 bytes,
  MD5 `9f353d96d7889c377349d692c3905e5b`, SHA256
  `5a8faf7f5b51f351b0a1618c06b6b98a5f1a6758f1d39818de2c87df2a0bac4a`
  (mirror tuxfamily, web oficial con error MySQL ese día).

## Motor
- ioquake3 compilado nativo aarch64 en un servidor ARM (Oracle)
  (commit 52088b9, CMake 3.28.3 en espacio de usuario, gcc 11.4,
  -O2 -mcpu=cortex-a53): cliente + dedicado, renderer OpenGL1,
  sin HTTP/curl, sin opus/voip/mumble, vorbis/jpeg/zlib internos,
  OpenAL por dlopen. Módulos nativos OA de `openarena 0.8.8+dfsg-7`
  y QVM oficiales en los pk3.
- DT_NEEDED cliente/renderer: solo SDL2, libm, libc. GLIBC máx 2.34.
- gl4es probado de AssaultCube (`libGL.so.1`+`libEGL.so.1`, único, helper
  libgl de PortMaster, LIBGL_ES=1/BATCH/NOERROR/FASTMATH).
- Librerías empaquetadas dereferenciadas: solo cadena OpenAL
  (openal/sndio/asound/bsd/md) para el dlopen de audio.
  Externas del firmware: SDL2, libc/libm.
  Audio OpenAL con sondeo ALSOFT pulse→pipewire→alsa→null
  (`OA_AUDIO` en OpenArena.sh), lección Speed Dreams v11.

## Datos y recorte
- 9 pk3 oficiales de `baseoa/` intactos (391 MiB, compatibles pure),
  fuera missionpack, binarios x86/mac/win y docs salvo licencias.
  72 mapas, 71 AAS de bots, 33 bots, 20 modelos.
- Rendimiento por cvars en `baseoa/autoexec.cfg`: picmip 1, vertexLight,
  sin luces dinámicas/sombras, 640×480 forzado en el lanzador.
- Recorte futuro estimado a 180–230 MiB deduplicando VFS y bajando
  texturas >256 px (detalle en data/NOTES.md §6); no hecho en POC para
  no perder compatibilidad pure antes de medir fps.

## Español y controles
- `baseoa/zzz-espanol.pk3`: botones de menú redibujados en español
  (JUGAR, PARTIDA, ATRAS, ACEPTAR…). El UI QVM sigue en inglés en
  textos internos; traducción completa exige recompilar gamecode.
- Twin-stick gptokeyb: izquierdo WASD, derecho ratón (mira+cursor),
  RT disparar/clic, LT/A saltar, A confirmar, B atrás/pausa,
  X/Y armas, L1 agacharse, R1 zoom, Select marcador, Select+Start salir.
  Binds en `baseoa/autoexec.cfg`; sensibilidad solo ahí o `mouse_scale`
  en `openarena.gptk`, no ambos.

## Paquete
- `assemble.py` + `package.py` reproducibles en esta carpeta.
- Zip determinista (reempaquetar da el mismo MD5), port.json version 4,
  validador autoinstall OK, auditoría DT_NEEDED sin faltantes,
  sin symlinks ni .so diminutos, portada 640×480 compuesta con
  levelshot+logo oficiales GPL.

## Pruebas
- Local: validador, auditorías, bash -n, determinismo.
- Oracle ARM: motor compilado y dedicado probado con mapa oa_dm1 y
  bots Sarge+Penguin: AAS cargado, 33 bots/58 arenas parseados,
  bots conectados, recogiendo armas y matándose (log en
  ~/mise-test/openarena/test/oracle-ded2.log en el servidor).
  Cliente GUI no renderizó en Oracle: Xvfb del taller falla por
  xkbcomp y la SDL jammy de prueba no abre X11; no es fallo del paquete.
- Solo hardware RG40XX H puede probar: KMSDRM/gl4es/Mali fps, mando
  H700, audio real Knulli, autoinstall y portada en la biblioteca.

## POC v2 (2026-12-14, log de hardware real)
- v1 en RG40XX H: renderer/gl4es inicializa, luego recrea ventana/contexto
  y EGL Mali aborta `close_fd`, señal 6, exit 2.
- Causa probable en código ioquake3: fullscreen SDL llama
  `SDL_SetWindowDisplayMode` con formato según r_colorbits (16→RGB565);
  si Mali fbdev lo rechaza, el bucle de modos reintenta creando
  ventana/contexto sin destruir el anterior.
- Arreglo sin recompilar: lanzador `r_fullscreen 0 + r_noborder 1`
  (640×480 borderless ocupa el panel), `r_colorbits/depthbits 0`,
  stencil 8, multisample 0, memoria por +set, developer 1 para log.
- Parche pequeño `openarena-parche-v2.zip` (7.936 B, MD5
  11ae829d2c0e7862c49d7b295072b9d6): solo OpenArena.sh,
  baseoa/autoexec.cfg e instrucciones. Completa v2 MD5
  e65be710587bee24b66ae95686ce0f7f, validador autoinstall OK.
- Oracle: bash -n y dedicado oa_dm1+bot exit 0 con autoexec v2.
  Cliente Mali/gl4es solo lo confirma hardware.

## POC v3 (2026-12-14, log v2 de hardware real, renderer recompilado)
- v2 borderless: SDL_CreateWindow failed mali-fbdev Can't create EGL
  window surface; reintentos gl4es y abort close_fd señal 6.
- Causa en sdl_glimp.c: ventana SDL_WINDOW_HIDDEN (Mali fbdev no crea
  superficie EGL oculta), fullscreen con cambio de modo y bucle de 16
  intentos recreando ventana/contexto sin destruir en fallo de modo.
- Parche patches/0001-mali-sdl-single-context.patch: ventana visible,
  SDL_WINDOW_FULLSCREEN_DESKTOP nativo, RGBA8888/depth16/stencil8,
  sin MSAA, un solo intento, fallo limpio sin recrear EGL.
- Renderer recompilado nativo en Oracle (gcc 11.4, -O2 cortex-a53),
  DT_NEEDED SDL2/libm/libc. Lanzador r_fullscreen 1, color24/depth16.
- Parche pequeño openarena-parche-v3.zip 385.747 B MD5
  7f66f609fa1c409a85b108ec6dc4bdbb (renderer+lanzador+autoexec).
  Completa v3 MD5 ab0dbf90f207c4f089dcf0dc5c5ef8f8, validador OK.
- Oracle: dedicado oa_dm1+bot Sarge salida limpia. Cliente Mali solo
  lo confirma RG40XX H.

## POC v4 (2026-12-14, log v3 de hardware real, receta SDL AssaultCube)
- v3: SDL_CreateWindow failed mali-fbdev Can't create EGL window surface
  antes del banner gl4es; despues safe-mode recreaba EGL y abortaba
  close_fd señal 6.
- Comparacion ports probados en RG40XX H: AssaultCube crea
  OPENGL|RESIZABLE|FULLSCREEN_DESKTOP, pos undefined, solo
  depth16/stencil0/MSAA0/double, sin RGBA ni perfil/version; Tux
  OPENGL|SHOWN|FULLSCREEN RGBA8888/depth24/stencil0 sin perfil;
  Speed Dreams HIDDEN|OPENGL contexto 2.1 compat y fullscreen despues.
  OpenArena v3 pedia RGBA8888+depth16+stencil8+contexto 1.1: combo
  rechazado por Mali fbdev al elegir config EGL en CreateWindow.
- Parche 0002: receta exacta AssaultCube + SDL_GL_ResetAttributes +
  log de receta; GLimp_Init sin safe-mode/fallback (ningun reintento
  ventana/EGL). Renderer recompilado nativo Oracle aarch64.
- Parche pequeño `openarena-parche-v4.zip` (386.563 B, MD5
  `2bce4ba93a02834df05bcd628e476e99`, SHA-256
  `29baabc03c430547bf3eea1aac147aba68152e5045c02f58cb3c5d66f4b7c574`;
  lanzador, renderer, autoexec, instrucciones y parche 0002).
  Completa `openarena-portmaster-v4.zip` MD5
  `b02db7e474522eab50fd0b073362c8b7`, validador autoinstall OK,
  auditoría DT_NEEDED sin faltantes. Entregada para prueba la noche del
  2026-12-14; dijo que seguiría sin prisa, quizá al día siguiente.
  Cliente Mali/gl4es, fps, mando y audio solo los confirma la RG40XX H.

## v5 (2026-12-14, veredicto en hardware real: funciona)
- Probada la v4 en la RG40XX H: «its aliveee, funciona, muy
  buenos gráficos y va fluido». Único pero: la mira iba un poco lenta
  con sensitivity 3.0. Sin veredicto aún de sonido ni online.
- Cambio v5, solo configuración: `seta sensitivity "4.5"` en
  `baseoa/autoexec.cfg` (único sitio). Documentado en autoexec, README,
  lanzador y .gptk que cada uno la ajuste ahí a su gusto, rango
  orientativo 3.5-6.0, y que NO se toque `mouse_scale` (queda 2560)
  porque se multiplicaría con sensitivity. Sin recompilar: renderer y
  binarios idénticos a v4 (diff de entradas: solo OpenArena.sh,
  README.md, autoexec.cfg y openarena.gptk, comentarios+valor).
- Completa `openarena-portmaster-v5.zip`: 412.488.931 B, 38 entradas,
  MD5 `6660acc1c4e48e581a3d67f7df59f48e`, SHA-256
  `c91920f16fcb23e7be0b2f3c0280cd927d70c46f23e35adde78b013cb0bf973f`,
  determinista (reempaquetar da el mismo MD5), validador autoinstall
  OK, auditoría DT_NEEDED sin faltantes, port.json version 4.
- Parche pequeño `openarena-parche-v5.zip` para quien tenga la v4:
  10.881 B, 5 archivos de texto (lanzador, README, autoexec, .gptk e
  instrucciones), MD5 `2886726b2a20c134190c1c5889694345`, SHA-256
  `e2dbf4bad8b78f2016a89329ffe64c92b8c757a7e465ebcbbbb4844c04f6f81d`.
- README del paquete y post-telegram.md (largo+corto) actualizados a
  v5: probado en hardware, fluido, mira 4.5 ajustable por cada uno.
  Antes de publicar/compartir, re-buscar OpenArena en la app de
  PortMaster de la consola (ausencia en catálogo público 2026-12-14).

## v6 (2026-12-14 noche, OA_MOD para mods totales)
- Se preparó la v6 pequeña con OA_MOD probada con OAX en el
  Oracle. Sin recompilar y sin tocar lo que ya va fluido: diff de
  entradas contra v5 = solo OpenArena.sh y README.md cambiados +
  openarena/MODS.txt nuevo. Binarios, renderer, datos y
  sensitivity 4.5 idénticos a v5.
- Lanzador: OA_MOD vacío por defecto (sin fs_game, arranque idéntico a
  v5). Con OA_MOD=<carpeta> hermana de baseoa/ con .pk3 (o vm/*.qvm),
  pasa +set fs_game <carpeta> y crea home/<carpeta>/ para su config.
  Nombre inválido, carpeta reservada (baseoa/home/libs.*/gl4es.*) o
  carpeta ausente/vacía: aviso en log.txt y juego normal, nunca sin
  arrancar. Binds/sensitivity de baseoa/autoexec.cfg se siguen
  cargando si el mod no trae autoexec.cfg propio.
- Docs: README sección Mods + openarena/MODS.txt: mapas/modelos .pk3
  en baseoa/ o home/baseoa/; mods totales en carpeta propia con
  OA_MOD; solo QVM (binarios x86 no cargan en aarch64); licencia de
  contenido de comunidad a auditar antes de compartir;
  cl_allowDownload desactivado a propósito.
- Prueba OAX en Oracle (dedicado aarch64, oa_dm1): OAX Beta 52 oficial
  de github.com/OpenArena/gamecode/releases (oaxB52.zip 481.804 B,
  MD5 237cde54b31f7630505b22965c731866; oax.pk3 solo QVM
  ui/qagame/cgame). Con fs_game oaxB52 el search path pone
  oaxB52/oax.pk3 antes que baseoa, qagame.qvm cargado desde oax.pk3,
  bots Sarge+Penguin conectados y en partida, salida limpia exit 0
  (log ~/mise-test/openarena/oracle-oax-ded2.log en el servidor).
  Ojo: primera pasada sin descomprimir (no hay unzip en el Oracle)
  corrió con QVM de baseoa; repetida con python3 -m zipfile y
  verificada la procedencia del QVM. Cliente GUI con mod y mando solo
  lo confirma la RG40XX H.
- Lógica del lanzador probada local con binario stub, 6 casos: vacío
  (sin fs_game), oaxB52 válido (fs_game oaxB52), inexistente, ../evil,
  baseoa y nombre con espacio (estos últimos: aviso + juego normal).
- Completa openarena-portmaster-v6.zip: 412.491.304 B, 39 entradas,
  MD5 e084b1cfbb7aba5af82bb03493076daf, SHA-256
  ebaca472e5401a6a7953cd94549ed5e25b4b58522ce9df19a96e2cfcebf8377c,
  determinista, validador autoinstall OK, DT_NEEDED sin faltantes,
  port.json version 4.
- Parche pequeño openarena-parche-v6.zip: 9.788 B, 4 archivos de
  texto (lanzador, README, MODS.txt, instrucciones), MD5
  e987d5bd79cbf2f2eaef606cf195be85.

## v7 (2026-12-15): estela en el cielo + aviso skin
- Vídeo en RG40XX H: cielo blanco/amarillo con estela HOM al mirar arriba, 58-60 fps; aviso `WARNING: no shader for surface ... in skin models/players/tony/upper_default.skin`.
- Causa estela: ioquake3 solo limpia profundidad; si el shader del cielo no pinta vía gl4es/Mali en ese mapa, queda el frame anterior. Arreglo en renderer (`patches/0003-mali-sky-colour-clear.patch`): limpiar también color (negro) cada frame en `RB_BeginDrawingView`. El cielo válido se dibuja encima; no hace falta `r_fastsky 1` ni quitar `LIBGL_BATCH`. Recompilado nativo aarch64 en Oracle, solo `renderer_opengl1.so`.
- Causa aviso: `PRINT_DEVELOPER` en `tr_mesh.c`, visible por `developer 1` del lanzador. v7 pone `developer 0`. Skin Tony oficial solo define `u_body`; aviso inofensivo.
- Completa v7 MD5 `43dae3b94c2bff950a72a6512dfc52a9`, parche v7 MD5 `72510fc8c49381c769f7e452d93e7af8`. Validador OK, diff v6→v7 solo OpenArena.sh/README/renderer. Oracle: dedicado oa_dm1 bot Sarge OK con renderer v7 presente; cielo/Mali solo hardware.

## v1.0 (2026-12-15): controles + publicación
- En hardware: cielo perfecto, sin aviso rojo. Aceptar era B y atrás A: gptokeyb nombra por posición (a=south=rótulo B, b=east=rótulo A); cruzado en openarena.gptk (a=esc, b=enter). Rótulo A confirma/salta, B atrás/pausa; resto igual.
- Select marcador desaparecía al soltar (+scores): toggle vstr oa_scores en autoexec.cfg, pulsar on/off. cg_drawFPS 0 en v1.0.
- Completa openarena-portmaster-v1.0.zip 412.491.550 B, 39 entradas, MD5 ea89fff491396498f04a051ccbf5bd8f, SHA-256 5e73315536cb941519bf890a1898b90d770a7d97cfbecd46046f498436825091, validador OK, DT_NEEDED sin faltantes.
- Parche v1.0 desde v7 MD5 7586e90b76a0e409d75873c17e6db370. Mod OAX aparte, Telegram largo/corto y github-repo/ listos. Oracle SSH rechazó clave en esta sesión: sin prueba Oracle nueva; binarios idénticos a v7 probada en hardware salvo config.
