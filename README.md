This project stands as basic docker lamp that fit my needs. Its purpose is to be production ready (for small projects)

It's shipped with
- Php8.2 / Apache (PHP 8.4 images available, see [PHP 8.4](#php-84))
- Mysql8
- Redis
- Node

It also comes with a Makefile, and a set of useful commands (list available by running `make help`)

## Setup

### 1. Init

- You can run `make init`

Or

- Create `.env` from `.env.example` file
- Create the default vhost in `config/vhosts/default.conf` (you can use the template in `templates/vhosts/default.conf`)

You'll have then to configure you first vhost **before running the certification**

### 2. Build and run the containers


- You can run `make up` (Linux / Mac OS)

Or

- Run `docker-compose up -d`

### 3. Configure vhost

- Add your virtual hosts rules in `config/vhosts/default.conf`. You just need to define your non ssl rules. 
  - The certification script will create a `default-le-ssl.conf` file based on the domains defined in the `default.conf` file
  - You can change the base file in your `.env` by changing the value for `CERTIFY_BASE_VIRTUAL_HOST` 

### 4. Run certification (optional for local development)
- Run `make certs`

## Adding a site

Assumes the multi-site vhost layout from `templates/vhosts/prod.conf.example`,
copied to `config/vhosts/default.conf`. One site is two lines of config there,
but the **order of the steps below matters**: Apache refuses to start when
`SSLCertificateFile` points at a file that does not exist, so adding the vhost
before the certificate takes down every site on the server.

### 1. Put the application in place

```
www/myapp/            <- application root, must contain public/
```

The `LaravelSite` macro always serves `<approot>/public`. Nested paths work, so
an API in `www/myproject/api` gives an `approot` of `myproject/api`.

### 2. Point DNS at the server

Two `A` records — the apex and the `www` name — both to the server IP. Wait for
them to resolve before the next step: certbot validates over HTTP and fails on
records that have not propagated.

```bash
dig +short example.com www.example.com
```

### 3. Get the certificate — before touching the vhost

One certificate covering both names, so both macros can share a single lineage:

```bash
docker compose exec webserver certbot certonly \
  --webroot -w /var/www/empty \
  -d example.com -d www.example.com \
  --agree-tos -m you@example.com --no-eff-email
```

This works because the port-80 catch-all vhost serves `/var/www/empty` and
excludes `/.well-known/acme-challenge/` from its HTTPS redirect. Nothing else is
reachable over plain HTTP.

The lineage is created at `/etc/letsencrypt/live/example.com/`, which is
`config/ssl/letsencrypt/live/example.com/` on the host. Check it:

```bash
ls config/ssl/letsencrypt/live/
```

> Once the site is declared (step 4), `make certs` does this for you: it reads
> the `Use RedirectSite` / `Use LaravelSite` / `Use LaravelReverbSite` lines,
> groups the domains by certificate lineage and issues one certificate per
> lineage. It is safe to
> re-run — existing certificates are kept until they near expiry. Add
> `ARGS=--dry-run` to rehearse without consuming Let's Encrypt quota.
>
> For a brand new site you still need the explicit command above, because the
> vhost cannot be declared before its certificate exists. `make certs` is for
> everything afterwards.

### 4. Declare the site

Two lines in the sites section of `config/vhosts/default.conf`:

```apache
#                apex          -> www              cert lineage
Use RedirectSite example.com      www.example.com    example.com

#                domain           approot            cert lineage
Use LaravelSite www.example.com    myapp              example.com
```

Drop the `RedirectSite` line if you do not want an apex-to-www redirect. Keep
the `default.invalid` vhost first among the `:443` blocks — it is what answers
scanners hitting the bare IP.

**If the app has a websocket backend** (Laravel Reverb, Soketi...), use
`LaravelReverbSite` instead. Same three arguments, plus the internal address of
the websocket server:

```apache
#                     domain           approot   cert lineage   ws backend
Use LaravelReverbSite www.example.net   mygame    example.net    reverb:8080
```

`reverb:8080` is a service name on the shared compose network, not a public
domain: the backend is never exposed, the browser only ever reaches
`wss://www.example.net/app/...`. Only `/app` is proxied — `/apps` is the
event-publishing API and the application reaches it directly over the network.

The websocket container is not part of this stack. It belongs to the
application's own compose file, attached to the `lamp_default` network as
`external`. Keeping it out of here is deliberate: a single path variable in this
repo would mean only one project on the machine could ever have workers.

### 5. Validate and reload

```bash
docker compose exec webserver apachectl -t          # must print "Syntax OK"
make apache-restart
```

`apachectl -t` first is not optional: a graceful reload returns success even
when it fails, and silently keeps the previous configuration.

### 6. Check the result

```bash
docker compose exec webserver apachectl -S 2>&1 \
  | sed -n '/VirtualHost configuration/,/^ServerRoot/p'
```

Your two new vhosts should be listed, `default.invalid` still first on `:443`,
and `catchall.invalid` still alone on `:80`.

Then, from outside:

```bash
curl -sI http://example.com/ | head -1                  # 301 to HTTPS
curl -sI https://example.com/ | head -1                 # 301 to www
curl -sI https://www.example.com/ | head -1             # 200
```

### 7. Two things to finish

**`open_basedir`** only fails at runtime, never at `apachectl -t`. Browse the
app, upload a file, hit a page that writes to cache, then:

```bash
grep -ri open_basedir logs/apache2/www.example.com-error.log
```

Empty means you are done. Otherwise the message names the rejected path — add
its prefix to the `open_basedir` value in the macro.

**HSTS** is enabled by the macro. Browsers cache it for a year and refuse to
fall back to HTTP, so if you are not yet confident in the HTTPS setup, comment
the `Strict-Transport-Security` line out until you are.

## Connecting to the database

MySQL and Redis are published on `127.0.0.1` only (see `docker-compose.yml`).
They are **never** reachable from the network, on a local machine or on a
server. Everything below relies on that.

### From another container

Use the compose service name as the host — this is what the apps' `.env` should
contain:

```
DB_HOST=database
DB_PORT=3306
REDIS_HOST=redis
REDIS_PORT=6379
```

Credentials come from the root `.env` (`MYSQL_USER`, `MYSQL_PASSWORD`,
`MYSQL_DATABASE`, `REDIS_PASSWORD`).

### From the host machine

MySQL is exposed on the loopback interface, on the port set by
`HOST_MACHINE_MYSQL_PORT`:

```
Host      127.0.0.1
Port      3306          # HOST_MACHINE_MYSQL_PORT
User      root          # MYSQL_USER for a non-privileged account
Password  see .env
```

Any client works: TablePlus, DBeaver, Beekeeper Studio, HeidiSQL, the database
panel of PhpStorm...

For a shell instead:

```bash
make mysql              # bash inside the database container
mysql -u root -p        # then, inside it
```

### With Adminer

A web UI is available as an optional container, bound to `127.0.0.1` as well:

```bash
docker compose up -d adminer
```

Then open <http://127.0.0.1:8080> (`HOST_MACHINE_ADMINER_PORT`). The server
field is pre-filled with `database`.

> Do **not** put Adminer behind a vhost. Serving it over HTTP exposes a full
> database admin panel to the whole internet, and Adminer has a track record of
> CVEs. The container above keeps the same UI with nothing exposed.

### From a remote server

Nothing is open on the server: connect through an SSH tunnel. Pick **one** of
the two targets below depending on the tool you want to use — they are
alternatives, not successive steps.

**Using the Adminer web UI** — the container must be running on the server
(`docker compose up -d adminer`, once):

```bash
make adminer VPS=user@your-server
```

Leave it running, then open <http://127.0.0.1:8080> in your browser.

**Using a SQL client** (TablePlus, DBeaver, Beekeeper Studio, the `mysql` CLI…):

```bash
make db-tunnel VPS=user@your-server
```

Leave it running, then point your client at `127.0.0.1:3307`, with the
credentials from the server's `.env`. Local port 3307 is used so it does not
collide with a MySQL already running on your machine.

Both run in the foreground and `Ctrl+C` closes the tunnel. Running both at once
is fine but only useful if you actually use both tools.

To make it permanent, declare the forwards in your `~/.ssh/config` instead:

```
Host myvps
    HostName <ip>
    User <user>
    LocalForward 8080 127.0.0.1:8080
    LocalForward 3307 127.0.0.1:3306
```

A plain `ssh myvps` then opens both, and any client can point at
`127.0.0.1:3307`.

## Monitoring

[Beszel](https://beszel.dev) keeps the history of CPU, memory, swap, disk and
network for the machine and for each container, and sends alerts. Both
containers sit in the `monitoring` compose profile, so they never start on a
development machine. Like Adminer, the hub is bound to `127.0.0.1` and reached
through an SSH tunnel.

On the server:

1. Start the hub alone, the agent needs a key it hands out:

   ```bash
   docker compose --profile monitoring up -d beszel
   ```

2. From your machine, open the tunnel with `make beszel VPS=user@your-server`,
   then <http://127.0.0.1:8090> (`HOST_MACHINE_BESZEL_PORT`). The first visit
   creates the admin account.
3. Click **Add System**, enter `/beszel_socket/beszel.sock` as **Host / IP**,
   and copy the key and the token it shows into the server's `.env`, **without
   quotes** (the Makefile includes `.env` and would pass them on verbatim):

   ```dotenv
   COMPOSE_PROFILES=monitoring
   BESZEL_AGENT_KEY=ssh-ed25519 AAAA...
   BESZEL_AGENT_TOKEN=...
   ```

4. `docker compose up -d`, then confirm **Add System** in the hub: the system
   turns green.
5. Set up a channel in **Settings > Notifications** (ntfy, Telegram, Discord,
   email…), then the alerts from the bell on the system: disk above 80 %,
   memory above 90 %, status down.

> A hub running on the server it watches cannot report that this server is
> down. Pair it with an external check (UptimeRobot, Healthchecks.io…).

## Apache event + PHP-FPM

The `webserver` service comes in two variants, picked in `.env`:

| | `bin/php82` (default) | `bin/php82-fpm` |
|---|---|---|
| PHP | mod_php, inside Apache | PHP-FPM, same container (`start.sh`) |
| Apache MPM | prefork: one ~35 MB process per connection | event: one thread per connection |
| Websockets proxied to Reverb | one process each, while open | one thread each |
| Limits | `bin/php82/mpm_prefork.conf` (40 workers) | `bin/php82-fpm/mpm_event.conf` (1024 connections), `bin/php82-fpm/pool.conf` (8 PHP processes) |

Behind prefork, every open websocket holds a worker, so 40 workers cap a game
server at about 30 connected players. With event, connections are cheap and PHP
has its own ceiling: the limit becomes the CPU.

Everything else is shared: service name, mounts, `php.ini`, vhosts, certbot,
`docker compose exec webserver php …`. The vhost template works with both
(`<IfModule php_module>` around the mod_php-only directives). Errors from PHP
land in `docker logs <project>-webserver` instead of the Apache error log.

**Switching**, on the server:

1. The vhosts must not use mod_php directives outside an `<IfModule php_module>`
   block, or Apache refuses to start under FPM. A vhost file copied from an
   older template needs the `open_basedir` and `uploads` blocks of
   `LaravelSiteBody` as they are now in the template, then a reload while still
   on mod_php, which behaves exactly as before:

   ```bash
   make apache-restart
   grep -rnE "php_(admin_)?(value|flag)" config/vhosts/ www/*/.htaccess www/*/public/.htaccess
   ```

   Every hit must sit inside an `<IfModule php_module>` block.
2. Uncomment `WEBSERVER_BUILD` and `WEBSERVER_IMAGE` in `.env`, then pull the
   image built by the CI and recreate the container (a few seconds of downtime):

   ```bash
   docker compose pull webserver && docker compose up -d webserver
   ```

**Rolling back**: comment the two lines again and `docker compose up -d
webserver`. The previous image is still there as long as nobody ran
`docker image prune -a` in between.

## PHP 8.4

PHP 8.2 gets no security fixes after 2026-12-31, and some applications need
PHP >= 8.3. Each `webserver` variant has a PHP 8.4 twin, with the same
extensions:

| | PHP 8.2 (default) | PHP 8.4 |
|---|---|---|
| mod_php + prefork | `bin/php82` | `bin/php84` |
| PHP-FPM + event | `bin/php82-fpm` | `bin/php84-fpm` |

The CI publishes all four on every push to `main`, as
`ghcr.io/stephdotnet/<dir>:latest` and `ghcr.io/stephdotnet/<dir>:sha-<commit>`
(short lamp commit). The twins differ only by their `FROM` and two extension
pins whose 8.2 versions break on 8.4: redis 6.3.0 instead of 5.3.3, imagick
3.8.1 instead of a 2022 commit. A change to one Dockerfile goes into its twin
too, PHP security bumps included.

Nothing switches by default: the `webserver` service stays on PHP 8.2. Two ways
to use 8.4:

- **An application's own containers** (queue, scheduler, Reverb), declared in
  its compose file: pin the image of a given lamp commit rather than `latest`,
  e.g. `image: ghcr.io/stephdotnet/php84:sha-1234567`.
- **The `webserver` itself**: point `WEBSERVER_BUILD` and `WEBSERVER_IMAGE` at
  the 8.4 directory and image (commented examples in `.env.example`), then
  follow "Switching" above. This moves every site served by the webserver to
  8.4 at once: check each of them on 8.4 first.

The tuning files mounted by `docker-compose.yml` (`mpm_prefork.conf`,
`mpm_event.conf`, `pool.conf`) stay those of `bin/php82` and `bin/php82-fpm`
whatever the PHP version, as does `php.ini`: none of them is tied to a PHP
version. `bin/php84-fpm` holds identical copies of the `bin/php82-fpm` files
only because a Docker build context cannot read outside its directory.
