# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!--
Please ADD ALL Changes to the UNRELEASED SECTION and not a specific release
-->

## [Unreleased]
### Security
### Added
- Added .ai-instructions and ai/local/index.md from cs-template standard
- bats unit tests for build-pacman-nginx helpers; its main flow is now guarded so it can be sourced
### Fixed
- chaotic-aur package files fall back to the build origin when every mirror still returns 404/5xx
- Raised proxy_next_upstream_tries from 4 to 10 for package files so not-yet-synced mirrors don't fail
- Fixed missing trailing newline in firewall script
- Fixed WorkingDirectory typo in credfeto-linux-package-cache.service that broke every timer run
- Fixed unescaped $uri in the chaotic-aur rewrite and wrong mirror-count output in build-pacman-nginx
- Fixed CachyOS mirror detection in build-pacman-nginx; zero CachyOS mirrors is no longer fatal
- Fixed build-pacman-nginx config failing nginx -t; cache times are now literal per content type
- systemd unit for credfeto-linux-package-cache now runs as User=root from /root to fix CHDIR failures
- build-pacman-nginx DNS-checks mirrors, auto-prunes dead ones on nginx -t failure and re-ranks weekly
- prune_mirror_host now removes a dead mirror even when it is the last line of its mirrorlist file
- remove_mirror_from_array's nameref renamed so callers passing an array named arr no longer fail
- is_resolvable now retries DNS lookups before pruning a mirror, so a transient hiccup isn't fatal
- prune_mirror_host now matches on URL host boundaries so it no longer prunes substring-named mirrors
- needs_mirrorlist_refresh now treats an empty mirrorlist file as due for an early re-rank
- nginx -t retry loop: raised cap, fail clearly if Arch/Chaotic AUR list empties, log every attempt
- update now checks build-pacman-nginx's exit status instead of starting containers on a stale config
- mirrorlists/.gitignore now also covers the cachyos mirrorlist and the .ranked marker files
- Normalised EOF newlines/trailing whitespace and removed unused PROG (SC2034) so pre-commit passes
- Corrected 'Not defiled' typo to 'Not defined' in certs/generate error messages
- Cache serves chaotic-aur again: per-mirror server blocks follow https upstream redirects server-side
- Package-file locations now retry the next mirror on upstream 404 or 5xx responses (#23)
- Set persist-credentials: false on checkout steps in own workflows (#36)
- Workflows tag required jobs `@@required: merge`, so branch-protection sync runs again
### Changed
- Re-enabled TLS on pacman.local/flathub.local, 60-day cache for immutable files; /ping now = /health
- Moved pacman.local and flathub.local TLS back onto shared port 7777, distinguished by SNI
- Standardised build-pacman-nginx on the die/success/info shell output convention
- cache-watchtower now runs on a configurable cron schedule (WATCHTOWER_SCHEDULE) and cleans up images
- Replaced Watchtower with linux-cache-update.timer, an hourly ./update at UPDATE_MINUTE (#42)
### Deprecated
### Removed
- Removed dead pacoloco.yaml config, cache-pacoloco volume and unused arch-pkgs cache directory
- Removed cache-proxy service, config, certs and firewall rules; traffic now goes straight to nginx
- Removed cache-dozzle and cache-aur services, their volumes, nginx files, cert and README setup
### Deployment Changes

<!--
Releases that have at least been deployed to staging, BUT NOT necessarily released to live.  Changes should be moved from [Unreleased] into here as they are merged into the appropriate release branch
-->

## [0.0.0] - Project created