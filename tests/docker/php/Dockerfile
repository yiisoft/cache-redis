# Important! Do not use this image in production!

ARG PHP_VERSION
FROM php:${PHP_VERSION}-cli-alpine

RUN apk add --no-cache unzip zlib-dev libzip-dev libsodium-dev icu-dev autoconf g++ make \
    && docker-php-ext-install zip bcmath sodium intl \
    && { docker-php-ext-install opcache || true; } \
    && if ! php -m | grep -qi '^mbstring$'; then \
        docker-php-ext-configure mbstring --disable-mbregex \
        && docker-php-ext-install mbstring; \
    fi

# PHP 8.6 images no longer ship pecl and pcov 1.0.12 does not compile on PHP 8.6, so install pcov using PIE.
# The commit is the merge commit of krakjoe/pcov#134 (PHP 8.6 support) that still compiles on older PHP versions.
ARG PCOV_COMMIT=c96a5742073e1c42e1d519f5b64bcfce28b1c644

COPY --from=ghcr.io/php/pie:1.6.4-bin /pie /usr/local/bin/pie

RUN pie install --no-cache --no-interaction --no-build-tools-check --no-system-dependencies-check --skip-enable-extension \
        "pecl/pcov:dev-develop#${PCOV_COMMIT}" --enable-pcov \
    && docker-php-ext-enable pcov

COPY --from=composer:latest /usr/bin/composer /usr/local/bin/composer

ENV COMPOSER_ALLOW_SUPERUSER 1

WORKDIR /var/www

ENTRYPOINT ["sh", "tests/docker/php/entrypoint.sh"]
CMD ["sleep", "infinity"]
