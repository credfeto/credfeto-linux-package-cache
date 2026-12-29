# credfeto-linux-package-cache

docker compose for linux package cache for arch linux and flathub

Pacman Repos:

* core
* extra
* multilib
* chaotic-aur

Flatpak repos

* Flathub

## Server Setup

```bash
git clone https://github.com/credfeto/credfeto-linux-package-cache.git
sudo mkdir /cache
cd credfeto-linux-package-cache

./update
```

Additional recommended install

* Add firewall rules to allow the following TCP Ports
  * 8888 (plain) - for pacman repos, served directly by the nginx that `build-pacman-nginx` generates
  * 8776 (plain) - for flathub, served directly by the same nginx
  * 7777 (TLS) - shared by both pacman.local and flathub.local via SNI
* Use NGINX or another front end proxy to resolve more friendly urls and TLS e.g:
  * `https://pacman.example.com` points to ``https://<server>:7777`` (SNI: pacman.local)
  * `https://flathub.example.com` points to ``https://<server>:7777`` (SNI: flathub.local)

## Scheduled updates

`update` installs and enables `linux-cache-update.timer`, which runs `update` as root through
`linux-cache-update.service` once an hour, at a fixed minute with no random delay. Nothing else
updates the containers. It replaces the old `credfeto-linux-package-cache.timer`, which ran `update`
every 5 minutes; `update` removes that timer once the new one is in place. `install` now only runs
`update`.

Each run:

1. Pulls the checkout (`git pull --ff-only`) and, when that brought new commits, re-runs the new
   `update` once.
2. When run by hand, or when the pull brought new commits, sets up the host: the `/cache`
   directories and docker volumes, and the firewalld rules (`firewall`, which reloads firewalld).
3. Makes any missing certificate and runs `build-pacman-nginx`, which re-ranks the mirrors weekly,
   prunes dead ones and reloads the host nginx.
4. Pulls the images (`docker compose pull`) and runs `docker compose up -d --remove-orphans`,
   which recreates only the containers whose image or config changed, then removes dangling
   images (`docker image prune -f`). A run with nothing new recreates nothing.
5. Exits non-zero on any failure, so a failed run shows in `systemctl --failed`.

A manual `update` and the timer both hold `/run/linux-cache-update.lock`, so they never overlap: a
manual run while the timer's run is active stops with an error, and a timer run while a manual one
is active is skipped. As root, `update` runs git as the checkout's owner, so the scheduled pull
leaves no root-owned files in the checkout's `.git`.

| Variable        | Required | Default                               | Description                                                                |
|-----------------|----------|---------------------------------------|----------------------------------------------------------------------------|
| `UPDATE_MINUTE` | No       | minute of `WATCHTOWER_SCHEDULE`, `42` | Minute past each hour (`0`-`59`) at which `linux-cache-update.timer` runs. |

When `UPDATE_MINUTE` is unset, the minute comes from the minute field of an old
`WATCHTOWER_SCHEDULE` still in `.env` (`0 5 * * * *` or `5 * * * *` gives minute `05`), so a host
keeps its old Watchtower slot without an `.env` edit; with neither set, the timer runs at minute
`42` (the old Watchtower default). A schedule whose minute is not a single number stops `update`
before it changes anything: set `UPDATE_MINUTE` instead. Give each cache host its own minute, so the
two caches never update at the same time. After changing `UPDATE_MINUTE`, run `./update` to apply
it.

To update by hand and check the timer:

```bash
./update
systemctl list-timers linux-cache-update.timer
journalctl -u linux-cache-update.service --since -1d
```

## Client Setup

### pacman.conf

```ini
[core]
Server = https://pacman.example.com/repo/archlinux/$repo/os/$arch

[extra]
Server = https://pacman.example.com/repo/archlinux/$repo/os/$arch

[multilib]
Server = https://pacman.example.com/repo/archlinux/$repo/os/$arch


[chaotic-aur]
Server = https://pacman.example.com/repo/chaotic-aur/x86_64
```

note: could keep the existing include references and use CacheServer instead so it uses the Included mirrorlist as a
fallback to the cache:

```ini
[core]
Include = /etc/pacman.d/mirrorlist
CacheServer = https://pacman.example.com/repo/archlinux/$repo/os/$arch

[extra]
Include = /etc/pacman.d/mirrorlist
CacheServer = https://pacman.example.com/repo/archlinux/$repo/os/$arch

[multilib]
Include = /etc/pacman.d/mirrorlist
CacheServer = https://pacman.example.com/repo/archlinux/$repo/os/$arch


[chaotic-aur]
Include = /etc/pacman.d/chaotic-mirrorlist
CacheServer = https://pacman.example.com/repo/chaotic-aur/x86_64
```

### flatpak

```bash
sudo flatpak remote-modify --url=https://flathub.example.com/repo/ flathub-verified
```
