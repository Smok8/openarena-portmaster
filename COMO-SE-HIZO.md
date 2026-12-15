# 🛠️ Cómo se hizo OpenArena para PortMaster

Port de Smok, probado en RG40XX H (H700, Mali-G31, 1 GB RAM, Knulli,
640×480) a 58-60 fps.

## 🎮 Qué es
OpenArena 0.8.8, FPS de arena libre sobre el motor ioquake3. No es un
clon de Quake 3: usa su motor abierto, pero mapas, modelos y sonidos
son propios y GPL. Juego completo incluido, en inglés, bots offline.
El online por Wi-Fi aún no está probado en hardware.

## 🔧 Motor y compilación
- ioquake3 compilado nativo aarch64, renderer OpenGL 1.x sobre gl4es
  (GLES 1.1 Mali-G31), SDL2 del firmware.
- Datos oficiales 0.8.8 intactos: 72 mapas, 33 bots, 20 modelos.
- Twin-stick con gptokeyb: A confirma/salta, B atrás/pausa, RT dispara,
  Select marcador on/off, Select+Start salir. Mira sensitivity 4.5
  ajustable en `openarena/baseoa/autoexec.cfg`.

## 🐛 Problemas cazados en hardware
1. **EGL Mali abortaba al arrancar** recreando ventana/contexto.
   Arreglo: receta SDL de AssaultCube, depth 16/stencil 0, sin RGBA ni
   perfil de contexto, un solo intento. Parche 0002.
2. **Estela en el cielo** (hall of mirrors): el shader del cielo no
   pintaba vía gl4es y quedaba el frame anterior. Arreglo: limpiar
   también el color cada frame en el renderer. Parche 0003.
3. **Aviso rojo de skin**: era `developer 1` nuestro, no dato roto.
4. **A/B cambiados**: gptokeyb nombra por posición, no por rótulo.

## 🧩 Mods
Mapas/modelos `.pk3` a `openarena/baseoa/`. Mods totales en carpeta
hermana de `baseoa/` activados con `OA_MOD` en `OpenArena.sh`
(ej. OAX Beta 52, paquete aparte). Solo mods QVM; binarios x86 no
cargan en aarch64.

## 📦 Paquete
Zip determinista, validador autoinstall OK, portada 640×480.
Detalle completo en [BUILD.md](BUILD.md) y parches en `patches/`.
