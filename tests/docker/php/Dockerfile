# Important! Do not use this image in production!

ARG PHP_VERSION
FROM php:${PHP_VERSION}-cli-alpine

RUN apk add unzip zlib-dev libzip-dev libsodium-dev icu-dev autoconf g++ make

RUN docker-php-ext-install zip bcmath sodium intl \
    && docker-php-ext-install opcache || true # For backward compatibility with PHP versions below 8.5

# PHP 8.6 images no longer ship pecl and pcov 1.0.12 does not compile on PHP 8.6, so build pcov from source.
# The commit is the merge commit of krakjoe/pcov#134 (PHP 8.6 support) that still compiles on older PHP versions.
ARG PCOV_COMMIT=c96a5742073e1c42e1d519f5b64bcfce28b1c644
RUN apk add --no-cache --virtual .pcov-build $PHPIZE_DEPS \
    && mkdir -p /tmp/pcov \
    && curl -fsSL "https://codeload.github.com/krakjoe/pcov/tar.gz/${PCOV_COMMIT}" | tar xz --strip-components=1 -C /tmp/pcov \
    && cd /tmp/pcov \
    && phpize \
    && ./configure --enable-pcov \
    && make -j"$(nproc)" \
    && make install \
    && docker-php-ext-enable pcov \
    && cd / \
    && rm -rf /tmp/pcov \
    && apk del --no-network .pcov-build

# PHP 8.6 images no longer include mbstring, which PHPUnit requires.
RUN if ! php -m | grep -qi '^mbstring$'; then \
        docker-php-ext-configure mbstring --disable-mbregex \
        && docker-php-ext-install mbstring; \
    fi

COPY --from=composer:latest /usr/bin/composer /usr/local/bin/composer

ENV COMPOSER_ALLOW_SUPERUSER 1

WORKDIR /var/www

ENTRYPOINT ["sh", "tests/docker/php/entrypoint.sh"]
CMD ["sleep", "infinity"]
