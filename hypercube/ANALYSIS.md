# hypercube — Análisis de capacidades como tracker BitTorrent

Origen: <https://github.com/cynthia/hypercube.git> (un único commit: *"Import from
torrent sources"*). El propio binario se identifica como
`hypercube/1.1alpha tracker/0.1alpha … by anakata [anakata-hc@prq.se]`
(ver `hypercube.h:54`). "anakata" es el alias de Gottfrid Svartholm
(co-fundador de The Pirate Bay) y `prq.se` era el hosting sueco
relacionado; el README está escrito en sueco. Se trata, por tanto, de una
versión histórica del tracker que sirvió a TPB, no de un proyecto
mantenido.

> ⚠️ Código de 2006 (ver `DEADJOE` con fecha *Mon Aug 21 18:39:46 2006*).
> No usa TLS, no compila con `-Werror` limpio en toolchains modernas y
> tiene varios `XXX`/TODO en producción. Útil como referencia histórica;
> no recomendado para desplegar tal cual.

---

## 1. Arquitectura general

- **Lenguaje:** C puro, ~4.700 líneas (incluyendo `akbuf/` y `asio/`).
- **Modelo de E/S:** un único hilo, **event loop no bloqueante**
  (`main.c:5` → `mainloop()` → `net_wait_for_events()`).
- **Backend de eventos seleccionable en `asio/asio.h`:**
  - `select()` (`ASIO_USE_SELECT`)
  - `poll()` (`ASIO_USE_POLL`)
  - **`epoll()` en Linux ≥2.6** (por defecto, `ASIO_USE_EPOLL`)
  - RT-signals en Linux (experimental, `ASIO_USE_RTSIG`)
  - Incluso un wrapper en ensamblador (`asio/AKepoll.s`) para llamar a
    `epoll_*` directamente cuando la libc no exporta los símbolos.
- **Capacidad teórica:** `ASIO_MAX_FDS = 131072` y
  `LISTEN_BACKLOG = 65535` (`config.h:5`). Diseñado para cientos de miles
  de peers simultáneos en una sola máquina.
- **Buffers:** módulo propio `akbuf` (arenas con `akbuf_ctxh`/contextos)
  para evitar `malloc`/`free` por petición.
- **Hardening básico:** `chroot()`, cambio de UID/GID, `setsid`/fork,
  reload de config vía `SIGHUP` (`main.c:27-56`).
- **Optimización de transferencia HTTP:** `sendfile(2)` zero-copy en
  Linux (`USE_LINUX_SENDFILE`).

## 2. Es a la vez un **HTTP server** y un **tracker BitTorrent**

Comparte el mismo puerto: el servidor HTTP (`http.c`) primero comprueba
si la URI coincide con un *hook* del tracker; si no, sirve estáticos /
CGI. La tabla de rutas del tracker está en `http.c:557-565`:

```c
{ "announce",     tracker_serve_announce },
{ "announce.php", tracker_serve_announce },
{ "announcephp",  tracker_serve_announce },
{ "scrape",       tracker_serve_scrape   },
{ "scrape.php",   tracker_serve_scrape   },
{ "scrapephp",    tracker_serve_scrape   },
{ "status",       tracker_serve_status   },
{ "peers",        tracker_serve_peers    },
```

(Los alias `*.php`/`*php` existen para impersonar al tracker PHP previo
de TPB y no romper clientes ya configurados.)

El HTTP server además ofrece, fuera de tracker:

- **Virtual hosts** (`vhost name root` en config).
- **URL rewriting** con regex (`rewrite ^/~([^/]+)/?(.*) /bar/$1/$2`).
- **Tabla MIME** configurable.
- **CGI** (con `CGI_DEFAULT_PATH` y `application/x-cgi`).
- **Gzip** transparente vía sufijo `HCgz`.
- **HTTP keep-alive**, **`Range:`** (descargas parciales / reanudación).
- **ACLs** allow/deny por regex sobre IP y URI (`access.cfg`).

## 3. Endpoints del tracker

### `GET /announce` — `tracker.c:800`

Implementa BEP-3 clásico (announce HTTP con respuesta *bencoded*).
Parámetros aceptados:

| Param        | Obligatorio | Uso                                                |
|--------------|-------------|----------------------------------------------------|
| `info_hash`  | sí          | 20 bytes; identifica el torrent                    |
| `peer_id`    | sí          | 20 bytes; identifica el cliente                    |
| `port`       | sí          | puerto TCP en el que escucha el peer               |
| `uploaded`   | sí          | bytes subidos por la sesión                        |
| `downloaded` | sí          | bytes descargados por la sesión                    |
| `left`       | sí          | bytes restantes; `0` ⇒ se marca como **seeder**    |
| `event`      | no          | `started` / `completed` / `stopped` (prefijo de 3) |
| `ip`         | no          | IP declarada por el peer; rangos privados RFC1918 se descartan (`tracker.c:897-899`) |
| `compact`    | no          | si presente ⇒ respuesta compacta BEP-23 (6 bytes/peer) |
| `telia`      | no          | **filtro propio**: devolver solo peers cuya IP está en `telia.h` |

Características de la respuesta:
- Bencoded `d8:interval i<N>e 5:peers …e`.
- Dos intervalos: `tracker_init_interval` (120 s) la primera vez,
  `tracker_interval` (420 s) después.
- Selección de peers **aleatoria** (`send_peers`, `tracker.c:255`)
  limitada a `tracker_respnum` (por defecto 64). Si hay ≥2× peers que
  ese límite, arranca desde un offset aleatorio para distribuir.
- Anti-trampa rudimentario: si el `User-Agent` empieza por
  `"Ratio Fucker"` (cliente que falsifica ratio), pone `uploaded` y
  `downloaded` a 0 y lo loggea como *cheater* (`tracker.c:967-976`).
- Opción de compilación `INFOHASH_RESTRICTION`: si está activada,
  rechaza announces para info_hashes que no aparezcan en
  `tracker_infohash_file` con el mensaje *"this tracker is for torrents
  on TPB only"* (`tracker.c:830`). Es una **whitelist por torrent**.

### `GET /scrape` — `tracker.c:755`

BEP-48 (multi-info_hash no soportado: usa un único `info_hash`, o
ninguno → devuelve **todos** los torrents del tracker, *full scrape*).
Por cada torrent emite `complete`, `incomplete`, `downloaded`. Tiene un
TODO sin resolver sobre colisiones de hash (`/* XXX hash colls */`,
`tracker.c:790`).

### `GET /status` — `tracker.c:724`

Página HTML (o `?raw`) de **estadísticas en vivo**: número de torrents,
peers, seeders/leechers, conteos de announce/scrape/status/peers por
periodo, memoria usada por la tabla de peers, etc. Útil como panel de
operador. Subparámetros: `norefresh`, `raw`, `reset`, `rate`,
`show_torrents`. Se suele restringir con
`deny .* /status` en `access.cfg`.

### `GET /peers` — `tracker.c:579`

Dump completo de los peers conocidos en formato
`info_hash:ip:uploaded:downloaded:last_event`. Pensado como API interna
para herramientas; admite `?reset` y `?stopped`.

## 4. Estructuras de datos en memoria

- Dos hash tables fijas de tamaño **`PEER_HASH_SIZE = 0x100000`**
  (~1 048 576 buckets) declaradas en `tracker.c:5-6`:
  - `torrent_hash[]`: lista enlazada de peers indexada por `info_hash`.
  - `peer_hash[]`: misma tabla indexada por `peer_id`.
- Función de hash propia (`hash_buf`, `tracker.c:114`): XOR byte-a-byte
  sobre 4 bytes con semilla `0xf00fc7c8`. **No es criptográfica**; basta
  para repartir SHA-1 ya aleatorios.
- `peer_entry` (`tracker.h:16`) guarda por peer: IP raw + string, puerto,
  uploaded/downloaded (64-bit), seeder flag, último event, timestamps,
  contadores de hits, etc. Listas doblemente enlazadas dentro de cada
  bucket.
- Limpieza periódica (`refresh_peers`, `tracker.c:540`) recorre toda la
  tabla y purga peers que llevan `tracker_timeout` segundos inactivos
  (666 s por defecto) o `tracker_stopped_timeout` si emitieron *stopped*
  (600 s por defecto).
- `scramble_peers` (`tracker.c:209`) baraja aleatoriamente las listas
  para que cada bucket exponga peers distintos en `/announce`.

## 5. Sincronización entre trackers (clustering)

`tracker.c:315-503` implementa un protocolo **UDP propietario**
("AKhc") para sincronizar peers entre instancias hypercube
(load-balancing horizontal):

```
[magic 'AKhc' 4B][info_hash 20B][peer_id 20B][ip 4B][port 2B][seeder 1B][pad 1B]
```

- 48 bytes por entry; varias entries por paquete UDP (hasta
  `tracker_sync_size`, 1400 B por defecto).
- En cada `announce` no-`stopped`, se llama a `sync_peer()` que añade el
  peer al `syncbuf`; al alcanzar el tope se hace `sendto()` al
  `tracker_sync_addr` (configurable a una IP fija o a un broadcast).
- En el receptor, `handle_sync_packet()` los inserta en su tabla local
  marcados como `is_local = 0`, de modo que un cluster puede compartir
  peers casi en tiempo real (`tracker_sync_interval` = 15 s).

No hay autenticación ni cifrado: pensado para corret en LAN privada.

## 6. Estadísticas / persistencia opcional

- `tracker_statslog`: log textual de estadísticas.
- `tracker_sql_stats` + MySQL (`-DWITH_MYSQL` en `Makefile`): persiste
  contadores en una base `tracker` con credenciales en `tracker.cfg`.
  No persiste el estado de peers — la tabla vive **solo en RAM**.

## 7. Filtro Telia

`telia.h` es una lista hard-coded de **rangos CIDR del ISP sueco
Telia** (~474 entradas, `tracker.c:241` `is_telia()`). El parámetro
`?telia` en `/announce` hace que la respuesta contenga únicamente
peers dentro de esos rangos. Permite a clientes suecos hacer
*peer-selection geográfico* en LAN del ISP — más velocidad, menos
tránsito internacional. Es una pista clara de la herencia TPB.

## 8. Lo que **no** hace

- **Sin UDP tracker protocol (BEP-15)**: solo HTTP. El UDP que abre es
  exclusivamente el de sincronización propietaria.
- **Sin IPv6**: las IPs se manejan como `unsigned int` y `inet_addr()`
  de 4 bytes (`tracker.h:29`, `peer->ipraw[4]`).
- **Sin TLS / HTTPS** nativo.
- **Sin DHT / PEX / WebTorrent**.
- **Sin BEP-23 múltiple** en scrape, sin BEP-31 (límite del scrape).
- **Sin persistencia** del estado de peers (reinicio → tabla vacía;
  los clientes simplemente re-announce).
- **Sin autenticación** por passkey/usuario (no es un tracker
  "privado" estilo Gazelle/Ocelot).

## 9. Cómo compilar y arrancar

```sh
# Linux, libc con epoll moderno
cd hypercube
$EDITOR asio/asio.h     # confirmar ASIO_USE_EPOLL
$EDITOR config.h        # quitar #define DEBUG si no se quiere ruido
$EDITOR Makefile        # quitar -DWITH_MYSQL si no hay libmysqlclient
make
./hypercube             # lee CFG_FILE (por defecto /var/hctracker/hypercube.cfg)
```

Config mínima (`hypercube.cfg`):

```
listen_port  8000
listen_addr  0.0.0.0
default_root /var/www/
no background
include      tracker.cfg
```

Reload en caliente: `kill -HUP <pid>`.

## 10. Resumen ejecutivo

`hypercube` es un **HTTP tracker BitTorrent monolítico, single-process y
muy optimizado para latencia/throughput** sobre Linux+epoll. Sus rasgos
distintivos respecto a alternativas modernas (opentracker, chihaya) son:

1. **Cluster vía UDP** propio (`AKhc`).
2. **Whitelist de info_hash** y **filtro por ISP** (Telia).
3. **HTTP server completo** integrado (vhosts, CGI, sendfile, gzip,
   rewrite, ACLs) en el mismo binario.
4. **Pista anti-cheat** (detecta "Ratio Fucker").
5. **Tablas en RAM** de 1M buckets, sin persistencia.

Históricamente importante (corrió en TPB c. 2006-2008). Técnicamente,
para un despliegue actual conviene preferir
[**opentracker**](https://erdgeist.org/arts/software/opentracker/) o
[**chihaya**](https://github.com/chihaya/chihaya): mismo modelo de
event-loop, código mantenido, soporte UDP/IPv6/HTTPS.

## Notas sobre los archivos copiados

Se ha copiado el árbol tal cual del upstream (`git rm`'d el `.git`
anidado para no anidar repos). Incluye algunos artefactos que **no
forman parte del fuente** y podrían eliminarse:

- `main.o` — objeto compilado (binario).
- `Makefile~`, `tracker.c~`, `config.h~` — backups de **joe**/**vi**.
- `DEADJOE` — fichero de recuperación de **joe** tras un `SIGHUP`.

Si quieres, los limpio en un commit posterior.
