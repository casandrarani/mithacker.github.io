# Gazelle — Análisis de capacidades como tracker BitTorrent (privado)

Origen: <https://github.com/WhatCD/Gazelle.git> (1.082 commits, todos con
mensaje *"Empty commit"*). Es la **frontend web del antiguo
[What.CD](https://en.wikipedia.org/wiki/What.CD)**, una de las webs
privadas de música más conocidas (cerrada en nov. 2016 por una redada
en Francia). Tras el cierre, el código quedó público en GitHub bajo
`WhatCD/` y ha servido como base de prácticamente todas las webs
privadas estilo "Gazelle-clone" desde entonces
(Orpheus, Redacted, PassThePopcorn, BroadcasTheNet, EmpornoiumME,
Apollo, etc.).

> ⚠️ **Importante:** Gazelle por sí solo **no es un tracker BitTorrent**.
> Es una **plataforma web (PHP + MySQL + Memcached + Sphinx)** que
> gestiona usuarios, torrents, ratios, invites, foros, requests, wiki,
> colecciones, etc. El tracker real que sirve `/announce` y `/scrape` es
> **Ocelot**, un binario C++ que se incluye empaquetado en el propio
> repo (`ocelot-0.8.tar.gz`, `ocelot-1.0.tar.gz`). Por eso este
> documento analiza **ambos** componentes.
>
> Los ficheros `announce.php` y `scrape.php` del repo son **stubs de 1
> línea** que devuelven `d14:failure reason40:Invalid .torrent, try
> downloading again.e` — están ahí solo para que un cliente que apunte a
> la URL HTTP equivocada (la del frontend en vez de la del tracker)
> reciba un error bencoded en lugar de HTML.

---

## 1. Arquitectura global

```
   ┌─────────────┐   peer announce/scrape    ┌─────────────┐
   │ BitTorrent  ├──────────────────────────▶│   Ocelot    │
   │   client    │                           │ (C++, libev)│
   └─────────────┘                           └──────┬──────┘
                                                    │  passkey lookup,
                                                    │  ratio updates,
                                                    │  snatch records
                                                    ▼
   ┌─────────────┐   HTTPS (nginx + PHP-FPM)  ┌─────────────┐
   │   Browser   ├───────────────────────────▶│   Gazelle   │
   │             │   /torrents, /forums, …    │   (PHP 5.4) │
   └─────────────┘                            └──────┬──────┘
                                                     │
                                  ┌──────────────────┼──────────────────┐
                                  ▼                  ▼                  ▼
                            ┌─────────┐        ┌─────────┐        ┌─────────┐
                            │ MySQL   │◀──────▶│Memcached│        │ Sphinx  │
                            │ (155    │        │ (cache) │        │(search) │
                            │ tablas) │        └─────────┘        └─────────┘
                            └─────────┘
                                  ▲                                     ▲
                                  └─────── cron jobs (schedule.php, peerupdate.php,
                                           indexer) ────────────────────┘
```

Comunicación **Gazelle ⇄ Ocelot**: TCP plano vía
`fsockopen(TRACKER_HOST, TRACKER_PORT)` con dos secretos preconfigurados
(`TRACKER_SECRET` y `TRACKER_REPORTKEY`, 32 chars cada uno) que
autentican las peticiones administrativas
(`gazelle/classes/tracker.class.php:18-176`).

## 2. Stack y dependencias

### Gazelle (frontend)
Del `README.md`:
- **Nginx** (recomendado) ante **PHP 5.4+**.
- **MySQL** con esquema en `gazelle.sql` (~73 KB, **155 tablas**).
- **Memcached** (caché en RAM por sockets Unix).
- **Sphinx 2.0.6+** para búsqueda full-text (la conf `sphinx.conf` del
  repo ocupa 58 KB).
- Cron jobs (`docs/INSTALL.txt:23-27`):
  - `schedule.php` cada 15 min — tareas periódicas (rating, promociones,
    expiración de invites…).
  - `peerupdate.php` cada 15 min — refresca contadores de
    seeders/leechers en `torrents` desde `xbt_files_users`.
  - `indexer` de Sphinx cada minuto (delta) y cada 12 h (full).

### Ocelot (tracker, en `ocelot-1.0.tar.gz` dentro del repo)
Del `ocelot-1.0/README.md`:
- **GCC 4.7+** (recomendado 4.8.1+), C++11.
- **Boost 1.55+**, **libev** (event loop), **MySQL++ 3.2+**.
- Opcional pero recomendado: **TCMalloc** de Google.
- **Sólo IPv4**, **sólo TCP**, **sin HTTPS** nativo.

## 3. Ocelot — el tracker BitTorrent

### 3.1 Modelo de E/S

- **Single-thread event loop** sobre **libev** (`ocelot-1.0/events.h:6`,
  `events.cpp:23`).
- Tres clases (`events.h:32-46`):
  - `connection_mother`: socket de escucha; al `accept()` crea
    `connection_middleman`.
  - `connection_middleman`: por cada conexión maneja
    `handle_read` / `handle_write` / `handle_timeout` (libev).
  - `worker`: parsea la petición HTTP y devuelve el cuerpo de respuesta;
    no toca sockets.
- Parser HTTP propio (~150 líneas en `worker.cpp:64-264`): comentario
  literal *"ugly but fast"*. Lee `peer_id`, `info_hash`, `port`, `event`,
  etc. byte a byte sin regex.
- **Keep-Alive** opcional (config `keepalive_timeout`), pensado para
  cuando hay reverse-proxy delante.

### 3.2 URL de announce — peculiaridad

Ocelot **no** acepta `GET /announce?…`. La forma es:

```
GET /<passkey-32-chars>/announce?info_hash=…&peer_id=…&port=…&… HTTP/1.1
```

Es decir, la `passkey` (también llamada `torrent_pass` en MySQL —
columna `users_main.torrent_pass` de 32 chars) va en el **path**, no como
parámetro. Esto permite a Ocelot validarla sin parsear todo el
querystring (`worker.cpp:74-83` la copia con `input[5..36]`).

Acciones reconocidas según el primer carácter después de la passkey
(`worker.cpp:93-112`):

| Carácter | Endpoint               | Auth                         |
|----------|------------------------|------------------------------|
| `a`      | `/<passkey>/announce`  | passkey debe estar en `users_list` |
| `s`      | `/<passkey>/scrape`    | idem |
| `u`      | `/<secret>/update`     | passkey debe ser `site_password` (la usa Gazelle) |
| `r`      | `/<reportkey>/report`  | passkey debe ser `report_password` |

### 3.3 Announce — qué impone Ocelot

`worker::announce()` en `worker.cpp:266-525`. Comportamiento clave:

- **Sólo respuestas compactas** BEP-23: si no llega `&compact=1` →
  `error("Your client does not support compact announces", …)`
  (`worker.cpp:269-271`). Esto es muy restrictivo y descarta clientes
  antiguos.
- **Whitelist de clientes**: si la tabla `xbt_client_whitelist` tiene
  filas, el `peer_id` debe empezar por uno de los prefijos permitidos
  (`worker.cpp:299-311`); si no, *"Your client is not on the whitelist"*.
  Esto es lo que bloquea a clientes "RatioMaster" o forks
  modificados — clásico anti-cheat de trackers privados.
- Calcula `peer_key = peer_id[12 + (tor.id & 7)] + userid + peer_id`
  (`worker.cpp:314-318`) — el prefijo aleatorio reduce colisiones de
  `peer_id` y aleatoriza el orden en la lista para distribuir peers en
  la respuesta.
- Mantiene **dos `peer_list` por torrent** (`ocelot.h:44`):
  `seeders` (left == 0) y `leechers`. Mueve peers entre listas al
  recibir `event=completed`.
- Si el cliente **decrece** uploaded/downloaded entre dos announces
  (típico de reinicio o cheating), simplemente sobreescribe sin
  acumular delta (`worker.cpp:393-397`).
- **Tres modos de torrent** vía enum `freetype` (`ocelot.h:36`):
  - `NORMAL`: cuenta upload y download normal.
  - `FREE` (freeleech): el download **no** cuenta para el ratio del usuario.
  - `NEUTRAL`: ni upload ni download cuentan.
- **Freeleech tokens**: cada torrent tiene un `tokened_users` set
  (`ocelot.h:47`); si el usuario tiene un token aplicado, su download
  para ese torrent es gratis y el token se marca como consumido
  (`worker.cpp:433-441`).
- Detecta `event=completed` como **snatch** y lo cuela en cola de
  `xbt_snatched`.
- IP: respeta `ip` / `ipv4` query param o `X-Forwarded-For` (para nginx
  delante). Las IPs `127.0.0.1` se marcan como *protected*.
- `numwant_limit` configurable: máximo de peers a devolver.

### 3.4 Scrape

`worker::scrape()`. Acepta múltiples `info_hash` en la misma petición
(BEP-48 múltiple). Devuelve `complete` / `incomplete` / `downloaded`
desde el estado en memoria, no de la DB.

### 3.5 Endpoint `/update` — control plane desde Gazelle

Lo invoca **únicamente Gazelle** a través de
`Tracker::update_tracker($Action, $Updates)`
(`gazelle/classes/tracker.class.php:18`). Acciones soportadas
(grep en `worker.cpp` / `gazelle/classes/`):

| Action            | Disparada por                                  |
|-------------------|-------------------------------------------------|
| `change_passkey`  | Reset de passkey del usuario                    |
| `add_torrent`     | Subida de un nuevo torrent                      |
| `delete_torrent`  | Borrado de torrent (`torrents.class.php:265`)   |
| `update_torrent`  | Cambio freeleech/neutral (`torrents.class.php:725`) |
| `add_user` / `remove_user` | Alta/baja/disable de usuario          |
| `update_user`     | Cambio de `can_leech`, clase, etc.              |
| `add_whitelist` / `remove_whitelist` | Whitelist de clientes        |
| `add_token` / `remove_token` | Freeleech tokens por usuario+torrent |

Esto le permite a Gazelle mantener Ocelot **sincronizado en caliente**
sin reiniciar ni recargar (`SIGUSR1` solo se usa como fallback).

### 3.6 Endpoint `/report` — estadísticas

`get=stats` y `get=user&key=<passkey>` (`tracker.class.php:91-113`).
Lo que alimenta el contador global de seeders/leechers que se ve en
el footer de la web y los contadores por usuario en su perfil.

### 3.7 Persistencia en MySQL

Ocelot escribe en cola y *flushea* periódicamente
(`db.cpp`, ~626 líneas) a:

- **`xbt_files_users`** (`gazelle.sql:1834`) — un row por
  `(peer_id, fid, uid)`: bytes subidos/bajados, velocidad, useragent,
  remaining, etc. **Esta tabla es el estado vivo del swarm.**
- **`xbt_snatched`** (`gazelle.sql:1859`) — log de descargas completadas
  por usuario.
- **`users_main`** — incrementos a `Uploaded` / `Downloaded`.
- **`torrents`** — Seeders, Leechers, Snatched (recalculados, no
  cumulativos).

El estado autoritativo del **swarm vive en RAM** dentro de Ocelot; MySQL
es sólo persistencia. Al arrancar (`db::load_torrents`,
`db::load_users`) se rebuilda todo. Cron de `peerupdate.php` refresca
contadores agregados en la página del torrent.

### 3.8 Operación

- `-c /etc/ocelot.conf` y `-v` (verboso).
- `SIGHUP` → recarga la conf sin parar
  (`ocelot.cpp:28-37`).
- `SIGUSR1` → recarga torrents/users/whitelist desde MySQL en un hilo
  separado.
- `SIGINT/SIGTERM` → `worker.shutdown()` espera flush y termina limpio.

## 4. Gazelle — la plataforma web

### 4.1 Layout del repo

- ~633 ficheros PHP en `sections/` (45 áreas) y `classes/` (~90 clases).
- Sin framework MVC: cada `*.php` del root es un dispatcher que hace
  `require('classes/script_start.php')` y luego routea a
  `sections/<name>/<action>.php` por `$_REQUEST['action']`.
- `templates/` con plantillas, `design/` (header/footer comunes),
  `static/` (CSS/JS/imágenes).
- `irc_raw.php` para integración IRC; `feeds.php` para RSS;
  `opensearch.php` para OpenSearch.

### 4.2 Subsistemas relevantes (no exhaustivo)

- **Gestión de torrents** (`sections/torrents/`, `classes/torrent*`):
  upload de `.torrent` (parser bencode en `classes/bencodedecode.php`,
  `bencodetorrent.class.php`), agrupación por *torrent group* (release)
  con múltiples versiones (FLAC/MP3/V0/V2/320/etc.), cover art, tags,
  *trumpable* dupes, descarga ZIP de colecciones (`zip.class.php`).
- **Búsqueda** (`classes/sphinxql*`, `torrentsearch.class.php`):
  query builder propio sobre SphinxQL; índices delta + main; búsqueda
  por tags, género, año, formato, encoding, leech status…
- **Foros + posts** (`sections/forums`, `classes/forums.class.php`):
  hilos, posts con BBCode, sticky, locked, polls, quote-notifications,
  per-class read/write permissions.
- **Requests/bounties** (`sections/requests`, `requests.class.php`):
  el sistema de peticiones con *bounty* en bytes — el modelo de
  *crowd-funded* uploads tan característico de What.CD.
- **Collages** (`sections/collages`): listas curadas de torrents
  (recomendaciones, charts, themed).
- **Wiki** (`sections/wiki`, `wiki.class.php`) con `wiki_revisions` y
  permisos `MinClassRead/Write`.
- **Bookmarks**, **subscripciones**, **friends list**, **inbox** de
  mensajes privados (`inbox.class.php`), **staff PM**.
- **Notificaciones**: filtros guardados por usuario que disparan al
  uploadear (artists, tags, formats, year range —
  `users_notify_filters` en `gazelle.sql:1620`); push opcional vía
  Pushbullet y Notify-My-Android (`pushserver.class.php`, `NMA_API.php`).
- **Donaciones** (`donations.class.php`, `donationsbitcoin.class.php`,
  `bitcoinrpc.class.php`) — recompensas (badges, invites extra) por
  donar, incluyendo BTC vía RPC.
- **Last.fm scrobbling** (`lastfm.class.php`, `lastfmview.class.php`).
- **API** (`api.php`, `sections/ajax`, `sections/api`): endpoints AJAX
  +  API de aplicaciones registradas (tabla `api_applications`,
  `api_users`) con OAuth-like bearer tokens.

### 4.3 Sistema de permisos / clases

- Tabla `permissions`: cada clase de usuario es una serialización PHP
  de un array `[permission_name => 1]`. ~100 permisos
  (`gazelle.sql:1876`). Clases por defecto: `User` (100), `Member`
  (150), `Power User` (200), `Donor` (202), `Elite` (250), `Mod`
  (800), `Sysop` (1000) — el sistema "Class Level" para *gates*
  (`MinClassRead`, `MinClassWrite` en foros/wiki).
- `users_main.PermissionID` apunta a la clase; `CustomPermissions`
  añade overrides por usuario.
- `users_main.Class` y `Enabled` (`'0'`, `'1'`, `'2'`) controlan
  estado (pendiente, activo, baneado).

### 4.4 Anti-abuso

- **Invite-only** (`OPEN_REGISTRATION = false` por defecto;
  `STARTING_INVITES`, `DONOR_INVITES`).
- **Invite tree** (`invite_tree.class.php`, tabla `invites`):
  trazabilidad de quién invitó a quién (clave para bans en cadena).
- **Ratio enforcement**: `users_main.RequiredRatio`,
  `users_main.RequiredRatioWork` + `users_torrent_history`
  (tabla `gazelle.sql:1721`) calcula tiempo de seed.
- **Paranoia** (`paranoia.class.php`, `users_main.Paranoia`): el usuario
  decide qué información de su perfil es pública (ratio, snatched list,
  uploaded list, IP history).
- **`bad_passwords`** y `users_history_passwords`: políticas de
  contraseña + historial para evitar reuso.
- **`email_blacklist`** (`gazelle.sql:334`): dominios desechables
  bloqueados al registro.
- **IP geolocation**: `geoip_country` (alimentada desde MaxMind vía
  `/tools.php?action=update_geoip`), `users_geodistribution` para
  el mapa de stats.
- **`BLOCK_TOR`** y **`BLOCK_OPERA_MINI`** en config
  (`config.template:69-70`).
- **`autoenable.class.php`**: cola moderada para volver a habilitar
  cuentas desactivadas (peticiones de "reactiva mi cuenta").
- **Reports** (`reports.class.php`, `reportsv2.php`): denuncias de
  torrents (dupe, mala calidad, transcoded de lossy, etc.) — usa el
  enum de razones que **también** aparece en
  `ocelot-1.0/ocelot.h:50-74` para mensajes "torrent eliminado por…".

### 4.5 Caché

- **Memcached** envuelto en `cache.class.php`: prácticamente todo lo
  cacheable (perfiles, torrent groups, listados de foros, top10, stats)
  va por ahí.
- `$Cache->get_value(key)` / `cache_value(key, val, ttl)`. Invalidación
  manual por escritor.

## 5. Inventario de endpoints de root

```
ajax.php api.php announce.php artist.php better.php blog.php bookmarks.php
browse.php captcha.php chat.php collage.php collages.php comments.php
donate.php enable.php error.php feeds.php flush.php forums.php friends.php
image.php inbox.php index.php irc.php locked.php log.php login.php
logout.php opensearch.php peerupdate.php questions.php register.php
reports.php reportsv2.php requests.php rules.php schedule.php scrape.php
signup.php sitehistory.php staff.php staffblog.php staffpm.php stats.php
testing.php tools.php top10.php torrents.php upgrade.php upload.php
user.php userhistory.php whitelist.php wiki.php
```

`announce.php` y `scrape.php` son los **stubs bencoded** mencionados;
los demás son páginas reales del sitio.

## 6. Lo que **no** hace (limitaciones reales)

- **Sin IPv6** en Ocelot — sólo IPv4, sólo TCP. El README dice
  explícitamente *"can only track IPv4 peers"*.
- **Sin UDP tracker** (BEP-15).
- **Sin HTTPS** nativo en Ocelot (se pone nginx delante).
- **Obligatorio `compact=1`** — rechaza clientes que pidan respuesta
  bencoded clásica.
- **PHP 5.4** — código antiguo, `<?` short tags (no `<?php`), MySQL
  con mezcla de `MYI`/`InnoDB`, ningún ORM, queries `mysqli`/
  `mysql_query` directas. La rama no recibe security updates de 5.4.
- **MyISAM en algunas tablas** (en su día, varias acabaron migrando a
  InnoDB — ver `gazelle.sql`).
- **Commits "Empty commit"** — el repo público histórico de What.CD
  ocultaba los mensajes para evitar fingerprinting; el changelog real
  vive en `docs/CHANGES.txt`.
- Diseñado *específicamente para música* (categorías, formats FLAC/MP3,
  encoding flags, log/cue scoring). Adaptarlo a otros media types
  (vídeo, libros) requiere parchear `sections/torrents/`.

## 7. Cómo desplegar (resumen del `INSTALL.txt`)

```sh
# 1. memcached
memcached -d -m 5120 -s /var/run/memcached.sock -a 0777 -t4 -C -u nobody

# 2. MySQL
mysql -uroot < gazelle.sql

# 3. Sphinx (config en sphinx.conf)
indexer -c /etc/sphinx/sphinx.conf --all
searchd -c /etc/sphinx/sphinx.conf

# 4. Gazelle
cp classes/config.template classes/config.php
$EDITOR classes/config.php           # rellenar SITE_*, SQL*, TRACKER_*

# 5. Ocelot (tracker)
tar xzf ocelot-1.0.tar.gz && cd ocelot-1.0
./configure && make && sudo make install
$EDITOR /etc/ocelot.conf             # site_password = TRACKER_SECRET
ocelot -c /etc/ocelot.conf

# 6. Cron
*/15 * * * * php /var/www/schedule.php  $SCHEDULE_KEY
*/15 * * * * php /var/www/peerupdate.php $SCHEDULE_KEY
*    * * * * indexer -c /etc/sphinx/sphinx.conf --rotate delta requests_delta log_delta
5 0,12 * * * indexer -c /etc/sphinx/sphinx.conf --rotate --all
```

El primer usuario que se registre se convierte automáticamente en
**Sysop**.

## 8. Resumen ejecutivo

Gazelle es la **plataforma de referencia para trackers BitTorrent
privados**: aporta TODO el "site engine" (usuarios, ratios, invites,
foros, requests, wiki, búsqueda, API, donaciones, paranoia, reports)
salvo la parte de servir announces/scrapes, que delega en **Ocelot**,
un tracker C++/libev muy compacto (~3.2k LOC) optimizado para alto
throughput con estado en RAM y persistencia diferida a MySQL.

Características que lo diferencian de trackers públicos (opentracker,
chihaya, hypercube):

1. **Tracker privado por passkey** — auth en URL `/passkey/announce`.
2. **Whitelist de clientes BitTorrent** (`xbt_client_whitelist`).
3. **Ratio + freeleech + neutral + freeleech tokens** integrados con
   contabilidad en MySQL.
4. **Frontend completo** con foros, requests, wiki, invites, paranoia,
   búsqueda Sphinx y API.
5. **Control plane HTTP** entre site y tracker — el tracker se actualiza
   en caliente cuando un usuario cambia passkey, se marca un torrent
   freeleech, se borra un torrent, etc.
6. **Solo IPv4, solo TCP, solo compact** — restricciones explícitas de
   diseño.

Si lo que buscas es **levantar un tracker privado estilo Gazelle hoy**,
considera mejor uno de los forks mantenidos:

- [**Orpheus**](https://github.com/OPSnet/Gazelle) (música,
  modernizado, PHP 8, sin "Empty commit").
- [**Luminance**](https://github.com/Luminance/Luminance) (refactor de
  Gazelle para casos generales).
- [**Lemuria**](https://github.com/lemuriaproject/lemuria), forks de
  Apollo/Redacted, etc.

…y para el tracker, mira **chihaya** (Go) o variantes modernas de
Ocelot que ya soportan HTTP/2 y mejoras de concurrencia.

---

## Apéndice — ficheros clave para navegar

| Componente | Fichero                                       | Qué hace                                |
|-----------|------------------------------------------------|------------------------------------------|
| Tracker   | `ocelot-1.0/worker.cpp:64-264`                 | Parser HTTP + routing                    |
| Tracker   | `ocelot-1.0/worker.cpp:266-525`                | Lógica completa de announce              |
| Tracker   | `ocelot-1.0/events.{h,cpp}`                    | Mother / middleman / libev               |
| Tracker   | `ocelot-1.0/db.cpp`                            | Flush a MySQL, load_users, load_torrents |
| Tracker   | `ocelot-1.0/ocelot.conf.dist`                  | Conf por defecto                         |
| Bridge    | `gazelle/classes/tracker.class.php`            | RPC HTTP Gazelle → Ocelot                |
| DB        | `gazelle/gazelle.sql`                          | 155 tablas — esquema completo            |
| Frontend  | `gazelle/classes/script_start.php`             | Bootstrap de cada request                |
| Frontend  | `gazelle/classes/torrents.class.php:230-725`   | delete_torrent / freeleech notify        |
| Frontend  | `gazelle/sections/torrents/`                   | Upload, browse, peerlist, edit, snatchlist |
| Config    | `gazelle/classes/config.template`              | Plantilla de `config.php`                |
| Docs      | `gazelle/docs/INSTALL.txt`, `docs/CHANGES.txt` | Instalación + changelog real             |

Los tarballs `ocelot-0.8.tar.gz` y `ocelot-1.0.tar.gz` están en la raíz
de `gazelle/` sin extraer; si quieres, los extraigo y commiteo el
fuente expandido (más navegable) en un commit posterior.
