# Docker images behind the replica containers

Snapshot taken 2026-10-15 from the running stack (`docker ps`, `docker image inspect`, and
layer comparison), updated 2026-10-16 after every image was rebuilt for `advanced_search_tips`
1.2.3. Re-check after a rebuild.

## Image chain

All 16 replica sites are built from one chain. Each site has its own top-layer image, and all of
them sit on the same Lite image.

```
islandora/drupal:7.0.18                       isle-buildkit base (PHP 8.4.25), digest sha256:a62966380950…
  └─ islandora.io/isle-lite:local             Lite image: lite/drupal/Dockerfile (FROM ${REPOSITORY}/drupal:${TAG})
       │                                       + islandora-lite-site (drupal-11) + composer install → Drupal 11.4.8
       └─ islandora.io/isle-lite-<site>:local  per-site image: lite/site-image/Dockerfile (FROM lite)
                                               + the site's config/sync, custom code, theme, site-files
```

- `lite/drupal/Dockerfile` gets `REPOSITORY=islandora` and `TAG=${ISLANDORA_TAG}` from the
  build args of upstream's `drupal` service in `docker-compose.yml`.
- `lite/site-image/Dockerfile` is `FROM lite`, where `lite` is the build context
  `service:drupal` in `lite/sites/_template/docker-compose.site.yml`, i.e. the Lite image.
  Composer packages always come from the Lite image. A site adds only its configuration,
  custom code, themes and site files.
- Image names: `${REPOSITORY}/${COMPOSE_PROJECT_NAME}-<site>:${TAG}` (site template), with
  `REPOSITORY=islandora.io`, `COMPOSE_PROJECT_NAME=isle-lite` and `TAG=local` from `.env`.

## Per site

| Site | Container | Image | Built |
| --- | --- | --- | --- |
| arabww | `isle-lite-drupal-arabww-1` | `islandora.io/isle-lite-arabww:local` | 2026-10-16 |
| collections | `isle-lite-drupal-collections-1` | `islandora.io/isle-lite-collections:local` | 2026-10-16 |
| digital | `isle-lite-drupal-digital-1` | `islandora.io/isle-lite-digital:local` | 2026-10-16 |
| doris | `isle-lite-drupal-doris-1` | `islandora.io/isle-lite-doris:local` | 2026-10-16 |
| drrp-dragomans | `isle-lite-drupal-drrp-dragomans-1` | `islandora.io/isle-lite-drrp-dragomans:local` | 2026-10-16 |
| ecn | `isle-lite-drupal-ecn-1` | `islandora.io/isle-lite-ecn:local` | 2026-10-16 |
| find | `isle-lite-drupal-find-1` | `islandora.io/isle-lite-find:local` | 2026-10-16 |
| fjt | `isle-lite-drupal-fjt-1` | `islandora.io/isle-lite-fjt:local` | 2026-10-16 |
| griot | `isle-lite-drupal-griot-1` | `islandora.io/isle-lite-griot:local` | 2026-10-16 |
| gundagunde | `isle-lite-drupal-gundagunde-1` | `islandora.io/isle-lite-gundagunde:local` | 2026-10-16 |
| learn | `isle-lite-drupal-learn-1` | `islandora.io/isle-lite-learn:local` | 2026-10-16 |
| memory | `isle-lite-drupal-memory-1` | `islandora.io/isle-lite-memory:local` | 2026-10-16 |
| menus | `isle-lite-drupal-menus-1` | `islandora.io/isle-lite-menus:local` | 2026-10-16 |
| stories | `isle-lite-drupal-stories-1` | `islandora.io/isle-lite-stories:local` | 2026-10-16 |
| tamil | `isle-lite-drupal-tamil-1` | `islandora.io/isle-lite-tamil:local` | 2026-10-16 |
| xuar | `isle-lite-drupal-xuar-1` | `islandora.io/isle-lite-xuar:local` | 2026-10-16 |

Every site image is built on the current `islandora.io/isle-lite:local`, and that image is built
on `islandora/drupal:7.0.18`. All sites therefore run the same Drupal 11.4.8 on PHP 8.4.25 with the
same composer packages.

## `ISLANDORA_TAG` (resolved 2026-10-16)

Before 2026-10-16 the Lite image was built on `islandora/drupal:main`, while `.env` (and
`lite/env.sample`) pinned `ISLANDORA_TAG=7.0.18`. The 2026-10-16 rebuild uses the pin. The two
base images have different digests but identical contents: Alpine 3.24.1, PHP 8.4.25, nginx 1.30.4,
Composer 2.10.3, the same PHP modules and the same 179 apk packages.

## Commands to re-check

```bash
grep -nE '^(REPOSITORY|TAG|ISLANDORA_TAG|COMPOSE_PROJECT_NAME)=' .env
docker ps -a --filter name=isle-lite-drupal --format '{{.Names}}\t{{.Image}}' | sort
docker images --format '{{.Repository}}:{{.Tag}}\t{{.CreatedSince}}' | grep -E 'isle-lite|islandora/drupal' | sort

# Which base the Lite image sits on, and whether a site image sits on the current Lite image
# (an image is built on another when the other's layer list is a prefix of its own).
lite=$(docker image inspect islandora.io/isle-lite:local --format '{{range .RootFS.Layers}}{{.}} {{end}}')
for t in main 7.0.18; do
  b=$(docker image inspect "islandora/drupal:${t}" --format '{{range .RootFS.Layers}}{{.}} {{end}}' 2>/dev/null) || continue
  case "$lite" in "$b"*) echo "isle-lite:local is built on islandora/drupal:${t}" ;; esac
done
s=memory; l=$(docker image inspect "islandora.io/isle-lite-${s}:local" --format '{{range .RootFS.Layers}}{{.}} {{end}}')
case "$l" in "$lite"*) echo "${s}: on the current Lite image" ;; *) echo "${s}: built on an older Lite image" ;; esac
```

In zsh, write `${s}:local`, not `$s:local`: zsh reads `:l` as its lowercase modifier.
