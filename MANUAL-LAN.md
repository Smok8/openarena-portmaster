# 🏠 OpenArena en red local (LAN) con varias consolas

Manual para jugar **OpenArena para PortMaster** entre varias consolas
conectadas a la misma red Wi-Fi de casa. Es la gracia de este port:
todos con mando y en igualdad, sin que un jugador de teclado y ratón
os pula desde internet. 😄

> ⚠️ **Estado honesto:** el juego y los bots están probados en una
> RG40XX H, y el servidor dedicado se probó en un servidor ARM con
> bots. La partida LAN **entre dos consolas reales todavía no está
> probada en hardware**. Los pasos son los del motor ioquake3 y
> deberían funcionar, pero si algo falla, el log y la IP de cada
> consola son lo primero a revisar. Feedback bienvenido.

## ✅ Antes de empezar: que todas las consolas coincidan

Para que la partida entre, todas las consolas deben tener:

- **La misma versión del port** (recomendado: v1.0 en todas).
- **El mismo mod, o ninguno.** Si una consola lleva OAX activado con
  `OA_MOD` en `OpenArena.sh` y otra no, no entrará o entrará mal.
  O todas con el mismo `OA_MOD`, o todas con `OA_MOD` vacío.
- **Los mismos mapas y modelos `.pk3` extra.** El port lleva
  `cl_allowDownload` desactivado a propósito: el juego **no descarga**
  mapas del anfitrión. Si el anfitrión elige un mapa de la comunidad,
  cada consola debe tener ese `.pk3` copiado antes en
  `openarena/baseoa/` o `openarena/home/baseoa/`.
- **Nombres de jugador distintos.** El nombre inicial es «Smok» en
  todas; cámbialo en Ajustes del juego o editando `seta name` en
  `openarena/home/baseoa/q3config.cfg`, para saber quién es quién en
  el marcador.
- **La misma red Wi-Fi**, sin red de invitados de por medio. Algunas
  redes de invitados aíslan los dispositivos entre sí (aislamiento de
  clientes/AP) y la partida no se verá aunque haya internet.

No hace falta abrir puertos en el router: todo ocurre dentro de casa.
El puerto del juego es **UDP 27960** por defecto.

## 🎮 Opción A (recomendada): una consola crea la partida y juega

Una consola hace de anfitriona y además juega en ella. Es la forma
más sencilla, sin terminal ni servidor aparte.

### En la consola anfitriona

1. Conecta la consola a la Wi-Fi de casa y arranca **OpenArena**.
2. Entra en **Multiplayer → Create** (crear partida).
3. Elige **modo de juego** (deathmatch, equipos, capturar la
   bandera…) y **mapa**. Para la primera prueba, un mapa de serie
   pequeño, por ejemplo `oa_dm1`.
4. Pulsa **Next** para pasar a las opciones de servidor:
   - **Dedicated: No.** Así la anfitriona también juega. (`LAN` e
     `Internet` convierten esa consola en servidor sin jugador: ver
     opción B.)
   - **Pure Server: No** si lleváis mapas o mods extra; con todo de
     serie e idéntico en todas, puede ir en Sí. Ante la duda, No:
     en LAN de casa no pasa nada.
   - **Hostname:** el nombre que verán los demás, por ejemplo
     `Casa-Smok`.
   - Límites de frags/tiempo/banderas a vuestro gusto.
5. En la lista de huecos, deja **Open** los huecos para personas y
   pon **Bot** en los que quieras rellenar con bots (ver «Bots para
   rellenar» abajo). Los huecos en `----` quedan cerrados.
6. Pulsa **Fight / Go** y espera a estar dentro del mapa antes de que
   los demás busquen la partida.

### En las demás consolas

1. Misma Wi-Fi, arranca **OpenArena**.
2. Entra en **Multiplayer → Join** (unirse).
3. Pon la fuente de servidores en **Local** y pulsa **Refresh**
   (actualizar). Debería aparecer la partida por su hostname.
4. Selecciónala y entra. Si pide equipo, elige Red o Blue.

Si la partida no aparece en la lista local, entra por IP directa:

1. Averigua la IP de la consola anfitriona: en los ajustes de red de
   su firmware, en la lista de dispositivos del router, o por SSH con
   `hostname -I`. Será algo como `192.168.1.50`.
2. En **Multiplayer → Join**, usa la opción de especificar servidor
   (**Specify**) y escribe la IP, con puerto si hace falta:
   `192.168.1.50` o `192.168.1.50:27960`.
3. Escribir la IP con el stick es incómodo; un teclado USB/Bluetooth
   ayuda mucho para este paso. Por eso la lista **Local** es la vía
   preferida.

## 🖥️ Opción B: servidor dedicado (una máquina solo sirve)

Con un servidor dedicado nadie juega en la máquina que sirve: la
partida sigue aunque un jugador salga, y las consolas solo hacen de
clientes. Sirve una consola de sobra, un servidor ARM de casa o un PC.

El paquete incluye el binario dedicado aarch64
`openarena/openarena-ded.aarch64`, pero **no tiene entrada en el menú
de PortMaster**: se lanza desde terminal/SSH. En la consola o servidor
ARM, desde la carpeta del port ya instalado (`ports/openarena/`):

```sh
cd ports/openarena
./openarena-ded.aarch64 \
  +set fs_basepath "$PWD" \
  +set fs_homepath "$PWD/home" \
  +set com_basegame baseoa \
  +set dedicated 1 \
  +set net_port 27960 \
  +set sv_hostname "Casa-Smok" \
  +set sv_maxclients 8 \
  +set sv_pure 0 \
  +set bot_enable 1 \
  +set bot_minplayers 4 \
  +set g_gametype 0 \
  +map oa_dm1
```

Qué significa cada cosa:

| Opción | Para qué |
|---|---|
| `dedicated 1` | Servidor LAN. Con `2` sería servidor de internet: no lo uses en casa. |
| `net_port 27960` | Puerto UDP por defecto. Si está ocupado, el juego prueba 27961, 27962… y hay que unir con ese puerto. |
| `sv_hostname` | Nombre visible en la lista Local. |
| `sv_maxclients 8` | Huecos totales, personas + bots. |
| `sv_pure 0` | No exigir `.pk3` idénticos byte a byte; práctico en LAN con extras. |
| `bot_minplayers 4` | Rellena con bots hasta 4 jugadores en total; los bots salen según entra gente. `0` = sin relleno. |
| `g_gametype` | `0` deathmatch, `3` equipos, `4` capturar la bandera. |
| `+map oa_dm1` | Mapa inicial; cámbialo por el que quieras de serie. |

Para jugar con un mod total en el dedicado, añade el mismo mod que
lleven las consolas, por ejemplo `+set fs_game oaxB52`, y la carpeta
del mod debe estar en el servidor igual que en las consolas.

En un PC x86_64 se puede usar el OpenArena oficial o ioquake3 como
servidor dedicado con los mismos datos 0.8.8 y el mismo mod; esa
combinación concreta tampoco está probada con este port.

Los jugadores se unen igual que en la opción A: **Multiplayer →
Join → Local**, o por IP del servidor con puerto `27960`.

Para parar el servidor dedicado, `Ctrl+C` en su terminal o comando
`quit` en su consola.

## 🤖 Bots para rellenar la partida

- **Creando desde el menú:** en la lista de huecos, pon **Bot** en los
  huecos que quieras y elige nombre y equipo si el modo es por
  equipos. La dificultad se elige en las opciones de servidor
  (de `I Can Win` a `Nightmare!`).
- **En servidor dedicado:** `bot_minplayers N` mantiene N jugadores en
  total entre personas y bots. Es la forma cómoda: entran dos amigos
  y quedan dos bots; entra un tercero y un bot se va.
- Los bots cuentan como clientes: deja `sv_maxclients` con margen
  para personas y bots a la vez.

## 🧩 Mods en LAN: todos iguales

- Mapas/modelos `.pk3` sueltos: copiados en **todas** las consolas
  (y en el servidor dedicado si lo hay) antes de jugar. No se
  descargan solos.
- Mod total (OAX u otro): misma carpeta de mod y mismo `OA_MOD` en
  **todas** las consolas, y `fs_game` equivalente en el dedicado.
- Si una consola entra y se queda en «awaiting gamestate» o la echa,
  sospecha primero de mod o mapa distinto, no de la Wi-Fi.

Detalle de mods en `openarena/MODS.txt` del paquete.

## 🔧 Si no entra: lista de comprobación

| Síntoma | Qué mirar |
|---|---|
| No aparece en la lista Local | Misma Wi-Fi y no red de invitados; anfitriona ya dentro del mapa; fuente en **Local** y **Refresh**; prueba por IP directa. |
| Entra por IP pero no por lista | Normal en algunas redes: la difusión local puede estar filtrada. Juega por IP y listo. |
| `Awaiting connection…` sin fin | IP equivocada o de otra red; puerto distinto de 27960 (si el anfitrión ya tenía un servidor, puede estar en 27961); servidor no arrancado todavía. |
| Entra y la echa / gamestate eterno | Versión, mod (`OA_MOD`) o mapa `.pk3` distintos entre consolas. Igualad todo y reintentad. |
| «Server is full» | Huecos cerrados (`----`) o bots ocupando todo: abre más huecos Open o sube `sv_maxclients`. |
| Se ve el servidor pero con ping alto en casa | Wi-Fi saturada o consola lejos del router; acercaos, usad la banda de 5 GHz si la consola la soporta, y que la anfitriona sea la de mejor señal. |
| La anfitriona va a tirones al entrar gente | Que cree la partida la consola más potente o con mejor Wi-Fi, o pasa a servidor dedicado (opción B). |

Datos útiles para pedir ayuda: IP de cada consola, si entráis por
lista Local o por IP, versión del port y `OA_MOD` de cada una, mapa y
modo, y el `openarena/log.txt` de la anfitriona.

## 📌 Resumen rápido

1. Todas a la misma Wi-Fi, misma versión, mismo mod, nombres distintos.
2. Anfitriona: **Multiplayer → Create**, mapa de serie, **Dedicated:
   No**, huecos Open para personas y Bot para rellenar.
3. Las demás: **Multiplayer → Join → Local → Refresh** y a entrar; si
   no se ve, IP de la anfitriona con puerto **27960**.
4. Sin abrir puertos en el router: es red local, no internet.

Port de Smok, hecho para aprender y compartir con amigos. 🏟️
