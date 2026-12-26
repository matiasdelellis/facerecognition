# Nextcloud image with the FaceRecognition app and all its requirements
# (pdlib, bz2, and enough memory) already installed.
#
# Build it from the root of the repository:
#     docker build -f docker/Dockerfile -t facerecognition-nextcloud .
# or just use the compose file:
#     docker compose -f docker/compose.yaml up -d --build

ARG NEXTCLOUD_VERSION=34
ARG NODE_VERSION=20


##
## Assets: same steps than the `make build` rule of the Makefile.
##
FROM node:${NODE_VERSION}-bookworm AS assets

WORKDIR /build

RUN apt-get update && \
    apt-get install -y --no-install-recommends curl && \
    rm -rf /var/lib/apt/lists/*

COPY package.json package-lock.json ./
RUN npm ci

COPY . .

# npm run build (webpack) + the javascript-deps and js-templates rules.
RUN npm run build && \
    mkdir -p js/vendor && \
    cp node_modules/handlebars/dist/handlebars.js js/vendor/handlebars.js && \
    cp node_modules/lozad/dist/lozad.js js/vendor/lozad.js && \
    cp src/dialogs.js js/facerecognition-dialogs.js && \
    node_modules/handlebars/bin/handlebars src/templates -f js/facerecognition-templates.js && \
    curl -fsSL https://raw.githubusercontent.com/realsuayip/autocomplete/master/dist/autocomplete.js \
         -o js/vendor/autocomplete.js && \
    curl -fsSL https://raw.githubusercontent.com/mikeflynn/egg.js/master/egg.js \
         -o js/vendor/egg.js

# Leave in /app only what the appstore rule of the Makefile would ship.
RUN mkdir -p /app && \
    cp -a appinfo css img js l10n lib templates CHANGELOG.md LICENSE README.md /app/


##
## Nextcloud with the requirements of the app, and the app itself.
##
FROM nextcloud:${NEXTCLOUD_VERSION}-apache

# PIE, the installer of PHP extensions.
COPY --from=ghcr.io/php/pie:bin /pie /usr/local/bin/pie

ARG PDLIB_VERSION=^1.3

# pdlib is compiled against the dlib package of Debian, with a single job, as each
# compiler process needs a lot of RAM. libopenblas0 replaces the slower reference
# BLAS library that dlib would use otherwise.
RUN set -eux; \
    apt-get update; \
    apt-get install -y --no-install-recommends \
        libbz2-dev \
        libdlib-dev \
        libopenblas0 \
        unzip; \
    rm -rf /var/lib/apt/lists/*; \
    \
    docker-php-ext-install bz2; \
    pie install -j1 "goodspb/pdlib:${PDLIB_VERSION}"; \
    \
    php -r 'exit(extension_loaded("pdlib") && extension_loaded("bz2") ? 0 : 1);'; \
    php --ri pdlib

# The app is picked up from here by the entrypoint of the image, the first
# time that /var/www/html/custom_apps is populated.
COPY --from=assets /app /usr/src/nextcloud/custom_apps/facerecognition

# occ app:enable + occ face:setup, right after the installation of Nextcloud.
COPY docker/hooks/ /docker-entrypoint-hooks.d/
RUN chmod -R +x /docker-entrypoint-hooks.d/

# The app needs 1GB of memory just for the analysis of a single image.
ENV PHP_MEMORY_LIMIT=2048M
ENV PHP_UPLOAD_LIMIT=1024M
