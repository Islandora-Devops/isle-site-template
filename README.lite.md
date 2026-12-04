# Islandora Lite on isle-site-template

This repository is an unmodified clone of
[Islandora-Devops/isle-site-template](https://github.com/Islandora-Devops/isle-site-template)
(branch `lite`; `origin` is the digitalutsc fork, add `upstream` for the Islandora-Devops
repo) plus the files below. Production-site replicas on top of it are described in
`LOCALIZE.md` and `lite/sites/README.md`.

| Ours | Purpose |
| --- | --- |
| `custom.Makefile` | `lite-*` and `site-*` targets (`make help` lists them) |
| `docker-compose.lite.yml` | override: disables everything but drupal, mariadb, solr, blazegraph, cantaloupe, fits, traefik; points `drupal` at `lite/drupal`; shared Solr core volume for replicas; optional Cantaloupe config from `lite/cantaloupe/stage/` |
| `lite/env.sample` | `.env` defaults (`isle-lite`, `islandora.io`, `ISLANDORA_TAG`) |
| `lite/drupal/` | Lite drupal image: Dockerfile, env-driven `settings.lite.php`, s6 first-start install, `lite-hydrate.sh`, D11-safe drush settings command |
| `lite/site.ref` | the `islandora-lite-site` commit the Lite image is built from (`make lite-site`, `make lite-site-update`) |
| `lite/bin/` | `lite-site` (all `site-*` operations), `lite-site-pin` (site clone at the pinned commit), `lite-certs`, `timeout` shim for macOS |
| `lite/site-image/` | generic production-site image (FROM the Lite image) and its localize scripts |
| `lite/intake/` | handover intake: dump normalization, `.ibd` recovery, Solr and Cantaloupe config adaptation, assess |
| `lite/traefik/00-tls.yml` | mirror of upstream's `conf/traefik/00-tls.yml`, mounted over it: loads the self-managed (mkcert) certificate whatever `URI_SCHEME` is, so https keeps a trusted certificate on the http stack (upstream loads it only with `URI_SCHEME=https`) |
| `lite/cantaloupe/` | the stack's Cantaloupe config: your copy of production's in `conf/`, generated `stage/` (both git-ignored; see its README) |
| `lite/sites/` | one local working folder per production site, made by `make site-add` (ignored here except `_template/` and `README.md`) |
| `LOCALIZE.md` | design, runbook and troubleshooting for the production-site replicas |

## Quick start

```bash
make lite-init      # .env, override symlink, site clone + overlay, secrets, certs, image build
make lite-up        # upstream `make up` (starts the stack, waits for "Install Completed") + lite-ping
make lite-login     # drush uli
```

macOS note: upstream scripts need GNU `timeout`. When the host has none,
`custom.Makefile` puts `lite/bin/timeout` (a perl shim) on `PATH` for every make target,
so plain `make up` works too. `make lite-ping` is an extra readiness check.

Site: http://islandora.io (admin password: `cat secrets/DRUPAL_DEFAULT_ACCOUNT_PASSWORD`).
Dev-mode URLs: http://solr.islandora.io, http://blazegraph.islandora.io/bigdata/,
http://islandora.io/cantaloupe/iiif/2/, http://traefik.islandora.io.

HTTPS: `make traefik-https-mkcert && make lite-certs && docker compose up -d --force-recreate`, then
`make lite-hydrate` (and `make site-finalize SITE=<site>` for each replica).

Certificates: upstream `make init` (run by every `make lite-init`/`lite-up`) signs `certs/cert.pem`
with a CA that mkcert creates inside a throwaway container, which nothing on the host trusts.
`make lite-init` therefore ends with `make lite-certs` (`lite/bin/lite-certs`), which re-issues the
certificate with the host's own mkcert CA (`brew install mkcert nss`; it runs `mkcert -install` if needed)
and copies that CA to `certs/rootCA.pem` for the containers. It also deletes any copy of the host CA's
private key from `certs/`. Run `make lite-certs` yourself after a plain upstream `make init` or
`make traefik-https-mkcert`. If it reports that `rootCA.pem` changed, recreate the containers.

## Everyday

```bash
make lite-drush CMD="status"      # any drush command
make lite-shell                   # shell in the drupal container
make lite-hydrate                 # re-point Solr/Blazegraph/IIIF/FITS config at this stack
make lite-cantaloupe              # apply lite/cantaloupe/conf (production's Cantaloupe config) to cantaloupe
make lite-status                  # upstream status + active/disabled services
make sites                        # production replicas and their state
make down / make up               # stop / start (enabled replicas included), data kept
make clean                        # upstream: DESTRUCTIVE, removes volumes (replicas too), secrets, certs, .env
```

The Lite site tree lives at `lite/drupal/rootfs/var/www/drupal` (a clone of
`digitalutsc/islandora-lite-site`, branch `3.x`, git-ignored here). It is baked
into the image: after changing it, `make build && make up`. Replica images are built
`FROM` that image, so rebuild them too (`make site-build SITE=<site>`).

## Updating site packages (composer)

Every site, the Lite site and all replicas, runs the same composer set from the Lite image. It is
defined entirely by the `islandora-lite-site` commit pinned in `lite/site.ref`: `composer.json`,
`composer_site.json`, `composer.lock`, `assets/patches/` and `config/` travel together in that commit,
so a given commit of this repo always builds the same site. `make lite-site` checks the pinned commit
out in `lite/drupal/rootfs/var/www/drupal`, and the image build installs that `composer.lock` exactly.
Replicas never have composer packages of their own, so a module update means one lock change in the
site repo, one pin change here and a rebuild of every image.

To update one or more packages, e.g. after tagging a new release of a DSU module:

```bash
git -C lite/drupal/rootfs/var/www/drupal switch 3.x                     # 1. work on the site repo's branch
make lite-composer-update PKG="digitalutsc/advanced_search_tips"        # 2. update composer.lock in the site clone
git -C lite/drupal/rootfs/var/www/drupal commit -am "Update ..." && git -C lite/drupal/rootfs/var/www/drupal push
make lite-site-update                                                   # 3. check the new lock, move the pin to it
docker compose build                                                    # 4. rebuild the Lite image + every enabled replica image
docker compose up -d --wait                                             # 5. recreate the changed containers (~4 min with 16 sites)
make lite-drush CMD="updb -y"                                           # 6. run update hooks and rebuild caches, Lite site
for s in $(docker compose ps --services | sed -n 's/^drupal-//p'); do make site-drush SITE=$s CMD="updb -y"; done   #    ... and every running replica
git add lite/site.ref && git commit -m "Build islandora-lite-site <commit>"   # 7. record the pin
```

When `islandora-lite-site` changes on GitHub by itself (someone else's commit), start at step 3.
`make lite-site-update` (`lite/bin/lite-site-pin update`):

- fetches `origin/3.x` (or takes `TO=<commit>`, e.g. a local commit not pushed yet; it warns,
  since other checkouts cannot fetch it until it is pushed);
- lists the commits since the pin and what they change in the composer files, the lock,
  `assets/patches/` and `config/`;
- refuses if that commit's `composer.lock` is missing, its hash doesn't match `composer.json`, or a
  required package is not in it. Fix the lock in the site repo first (step 2); the pin is not changed;
- lists the package changes, checks the commit out and writes `lite/site.ref`;
- prints the remaining steps without running them. When packages were removed, uninstall their modules
  on every site that enables them *before* rebuilding, or those sites fail. A `config/` change applies to
  the Lite dev site only (`make lite-drush CMD="config:import -y"`); replicas keep their own config.

- Run composer only this way, never in a running container or on the host.
  `lite-composer-update` runs it in a throwaway container of the Lite image, on the clone's composer
  files and lock: that has `vendor/`, so the merge plugin loads `composer_site.json` and the lock gets
  its packages (a lock generated without it misses them, as the 241-package `drupal-11` lock did in
  October), and `ext-imagick`, with GitHub's API off. Unauthenticated API calls fail with `Could not
  authenticate against github.com` once the rate limit is used up.
- If Composer refuses because of a security advisory on a locked package (Drupal core on
  2026-12-03), add that package: `PKG="... drupal/core drupal/core-recommended drupal/core-composer-scaffold"`.
- Step 5 matters even without update hooks. Library, plugin and route definitions are cached in
  each site's **database**, which survives the rebuild, so without a cache rebuild a site keeps
  serving the old JS/CSS libraries. `updb` rebuilds the caches when it finishes; `CMD=cr` does
  only that.
- The build installs the lock exactly. The composer merge plugin is switched off for the build's
  `composer install` (see `lite/drupal/Dockerfile`): when installed into a fresh `vendor/` it would
  follow up with a `composer update` of every `composer_site.json` package ("Running composer update to
  apply merge settings"), which before 2026-12-03 moved packages past the lock on every build. To hold
  a package back, tighten its constraint in `composer_site.json` in `islandora-lite-site`.
- The base image is `islandora/drupal:${ISLANDORA_TAG}` from `.env`. A rebuild after changing
  that pin can change the PHP version. Compare it first (`docker run --rm --entrypoint php
  islandora/drupal:<tag> -v`).

## Updating from upstream

```bash
make lite-upstream-check   # must print nothing: no upstream file is modified
make lite-upstream-pull    # fetch + merge upstream main, lists mirrored files that changed
```

Then port changes by hand from `sample.env`, `docker-compose.yml`, `drupal/Dockerfile`,
`drupal/rootfs/etc/s6-overlay/` and `conf/traefik/00-tls.yml` into their `lite/` mirrors (`lite/env.sample`,
`docker-compose.lite.yml`, `lite/drupal/Dockerfile`, `lite/drupal/rootfs/etc/s6-overlay/`, `lite/traefik/00-tls.yml`).
The site-image and intake code depend only on the Lite image and the isle-buildkit helpers
(`/etc/islandora/utilities.sh`, `execute-sql-file.sh`).

## Production sites

Each production Islandora Lite site runs as an add-on in `lite/sites/<site>/` (a local,
git-ignored working folder): `make site-add SITE=<site>`, put the code, theme(s) and database handover in that
folder, then `make site-deploy SITE=<site>` (`site-intake` + `site-build` + `site-up`).
Copy-paste steps: `QUICKSTART.md`.
Handovers are composer project + database only: files are replaced by generic placeholders
and accounts by the Lite dev site's. See `lite/sites/README.md` and `LOCALIZE.md`.
