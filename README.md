# 🏟️ OpenArena para PortMaster

📸 **Capturas del port (640×480):**

![Portada](screenshots/cover.png)
![En juego](screenshots/screenshot.png)

![OpenArena 0.8.8 en partida](https://thumb.wikimedia.org/wikipedia/commons/thumb/a/a0/OpenArena_0.8.8_rocket.jpg/250px-OpenArena_0.8.8_rocket.jpg)

📸 Captura del juego 0.8.8 (Wikimedia Commons); la captura real en la
RG40XX H va en la release. Web oficial: https://openarena.ws/

Gracias al equipo de OpenArena y a ioquake3 por crear el juego y publicar
su código. OpenArena 0.8.8 compilado para aarch64 (H700: RG40XX H y
similares con Knulli/ROCKNIX). FPS de arena clásico sobre el motor
ioquake3: partidas contra bots sin conexión. El online por Wi-Fi
no está probado todavía. Juego en inglés y controles twin-stick.

> **Licencia limpia:** código y recursos son GPL, así que el juego completo
> va incluido en el paquete y se puede compartir tal cual.

## 📥 Instalación

Copia `openarena-portmaster-v1.0.zip` sin descomprimir a la carpeta
`ports/autoinstall/` de tu tarjeta (en Knulli: `/userdata/roms/ports/autoinstall/`)
y abre PortMaster para que lo instale. Luego arranca **OpenArena** desde
el menú Ports. Necesita dos sticks analógicos.

## 🎮 Controles

El mando se mapea con gptokeyb (`openarena/openarena.gptk`, editable);
los binds del juego están en `openarena/baseoa/autoexec.cfg`.

| Botón | Acción |
|--|--|
| Stick izquierdo | Moverse |
| Stick derecho | Apuntar / cursor en menús |
| RT (R2) | Disparar (clic en menús) |
| LT (L2) | Saltar |
| A | Confirmar en menús / saltar |
| B | Atrás en menús / pausa |
| X / Y | Arma siguiente / anterior |
| L1 | Agacharse |
| R1 | Zoom |
| L3 | Andar (precisión) |
| R3 | Centrar vista |
| Cruceta | Navegar menús; en partida, armas directas |
| Select | Marcador on/off (pulsar otra vez para quitarlo) |
| Start | Menú / pausa |

Salir: B o Start → Salir, o el atajo de PortMaster (Select+Start).

### 🎯 Sensibilidad de la mira (ajústala a tu gusto)

Viene a **4.5** de serie. Si la quieres más rápida o más lenta, edita
solo esta línea de `openarena/baseoa/autoexec.cfg`:

```
seta sensitivity "4.5"
```

Rango orientativo **3.5–6.0**: subir = mira más rápida, bajar = más
lenta y precisa. Cada uno que la deje a su gusto. **No toques
`mouse_scale` en `openarena/openarena.gptk`**: se multiplicaría con
`sensitivity` y la mira se volvería loca.

## 🤖 Jugar contra bots (sin conexión)

Desde el menú principal, la escalera de arenas de un jugador, o la
partida personalizada (skirmish) para elegir modo, mapa y bots: deathmatch,
deathmatch por equipos, capturar la bandera, eliminación, dominación
y más.

## 🏠 Jugar en red local (LAN) con varias consolas

La gracia del port: varias consolas en la misma Wi-Fi, todos con
mando. Una crea la partida (**Multiplayer → Create**, Dedicated: No)
y las demás entran por **Multiplayer → Join → Local**, o por IP con
puerto UDP 27960. Bots para rellenar, servidor dedicado incluido y
solución de problemas, paso a paso en [MANUAL-LAN.md](MANUAL-LAN.md).
Aún sin probar entre dos consolas reales: feedback bienvenido.

## 🌐 Jugar online

Con Wi-Fi conectado, desde el menú multijugador: buscar servidores o
conectar por IP. El online por internet aún está sin probar en
hardware, feedback bienvenido.

## 🧩 Mods y contenido de la comunidad

Dos niveles, no los mezcles:

**Mapas, modelos y packs de texturas (.pk3 sueltos):** cópialos a
`openarena/baseoa/` o a `openarena/home/baseoa/` (esta última sobrevive
a reinstalar el paquete si no borras `home/`). Aparecen en los menús al
arrancar, sin tocar nada más.

**Mods totales (gameplay nuevo, ej. OAX):** van en su propia carpeta,
hermana de `baseoa/`, es decir `openarena/<mod>/` con sus `.pk3`
dentro. Para activarlo, edita `OpenArena.sh` y pon el nombre de la
carpeta en la línea `OA_MOD=${OA_MOD:-}`, dejándola por ejemplo
`OA_MOD=${OA_MOD:-oaxB52}`. Vacío = juego normal. Si la carpeta no
existe o no tiene `.pk3`, el lanzador avisa en `log.txt` y arranca el
juego normal, nunca se queda sin arrancar. La configuración del mod se
guarda aparte en `openarena/home/<mod>/`; tus binds y la sensibilidad
de `baseoa/autoexec.cfg` se siguen usando si el mod no trae su propio
`autoexec.cfg`.

Compatibilidad: solo mods con código QVM (la mayoría). Los que traigan
binarios nativos de PC (`.dll`/`.so` x86) no cargarán en esta consola
aarch64. Y ojo con la licencia si compartes un pack: mucho contenido
de Quake 3 no es libre; para uso personal no hay problema.

Detalle en `openarena/MODS.txt`.

## 🌍 Idioma

El juego está en inglés; solo los botones principales del menú están
redibujados en español (`zzz-espanol.pk3`). El resto de textos de la
interfaz sigue en inglés.

## 🔧 Notas técnicas

- OpenGL de escritorio mediante gl4es incluido (`gl4es.aarch64/`), sobre
  GLES 1.1 del Mali-G31. Renderer OpenGL 1.x de ioquake3, SDL2.
- Ajustes para el H700 en `baseoa/autoexec.cfg` (luz por vértice, sin
  luces dinámicas ni sombras, texturas reducidas, 60 fps con vsync).
  Resolución forzada a 640×480 desde `OpenArena.sh`
  (`OA_WIDTH`/`OA_HEIGHT` si tu pantalla es otra).
- Configuración y guardados en `openarena/home/baseoa/` (dentro del port).
  El nombre de jugador inicial es «Smok»; cámbialo en Ajustes o editando
  `seta name` en `openarena/home/baseoa/q3config.cfg`.
- Si algo falla, el lanzador deja `openarena/log.txt` con el diagnóstico
  (rutas, librerías con `ldd`, código de salida).

Port de Smok, hecho para aprender y compartir con amigos.


## 📦 Release v1.0

`openarena-portmaster-v1.0.zip` — MD5 `ea89fff491396498f04a051ccbf5bd8f`.
Parche desde v7 (`openarena-parche-v1.0.zip`, MD5
`7586e90b76a0e409d75873c17e6db370`) y mod OAX Beta 52
(`openarena-mod-oaxB52.zip`, MD5 `e445ce8c06a583a64cb482540207a60f`)
como paquetes aparte en la release.

## 🛠️ Cómo se hizo

Compilación nativa aarch64, receta SDL para Mali, parches, controles,
empaquetado y pruebas, todo contado en [COMO-SE-HIZO.md](COMO-SE-HIZO.md).
Diario técnico por versión en [BUILD.md](BUILD.md) y parches fuente en
[`patches/`](patches/).
