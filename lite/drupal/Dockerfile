# syntax=docker/dockerfile:1
# Islandora Lite drupal image. Mirrors ../../drupal/Dockerfile (upstream) and adds what
# isle-dc's `make lite_dev` used to install at runtime.
ARG REPOSITORY
ARG TAG
FROM ${REPOSITORY}/drupal:${TAG}

ARG TARGETARCH

# Lite needs ImageMagick (+ PHP imagick for media_thumbnails_pdf) and ffmpeg
# (media_thumbnails_video). Detect the PHP version instead of hardcoding it.
RUN apk add --no-cache imagemagick ffmpeg \
      "php$(php -r 'echo PHP_MAJOR_VERSION . PHP_MINOR_VERSION;')-pecl-imagick"

COPY --link rootfs /

# - The many GitHub vcs repositories exhaust the unauthenticated API limit, after which
#   composer falls back to git@github.com; the image has no ssh, so force https.
# - git >= 2.35 refuses repositories with a different owner ("dubious ownership").
# - The merge plugin is switched off for this install only, so composer.lock is installed exactly.
#   When the plugin is installed during a run (always, on a fresh vendor/), it follows up with a
#   `composer update` of every composer_site.json package, moving each to its newest release. The
#   lock already lists those packages (it is generated with the plugin active), so install doesn't
#   need it. composer.json is restored afterwards (allow-plugins isn't part of the lock's hash).
RUN --mount=type=cache,id=lite-drupal-composer-${TARGETARCH},sharing=locked,target=/root/.composer/cache \
    composer config -g use-github-api false && \
    composer config -g github-protocols https && \
    git config --system --add safe.directory '*' && \
    cp /var/www/drupal/composer.json /tmp/composer.json.orig && \
    composer -d /var/www/drupal config --no-plugins allow-plugins.wikimedia/composer-merge-plugin false && \
    composer install -d /var/www/drupal --no-interaction --no-progress && \
    mv /tmp/composer.json.orig /var/www/drupal/composer.json && \
    printf '\n// Islandora Lite: settings derived from the container environment.\ninclude "/etc/islandora/lite/settings.lite.php";\n' \
      >> /var/www/drupal/web/sites/default/settings.php && \
    chown -R nginx:nginx /var/www/drupal && \
    cleanup.sh
