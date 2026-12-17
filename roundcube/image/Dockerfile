FROM roundcube/roundcubemail:1.7.7-apache

# Temporary workaround for vulnerable upstream HTML5 dependency.
RUN set -eux; \
    cd /usr/src/roundcubemail; \
    composer require 'masterminds/html5:^2.12' \
        --no-update --no-interaction; \
    composer update \
        --no-dev \
        --with-all-dependencies \
        --prefer-dist \
        --no-interaction \
        --optimize-autoloader; \
    composer audit --no-dev
