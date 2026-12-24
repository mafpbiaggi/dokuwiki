# Stage 1: Build
FROM php:8.5.14-apache AS build
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
      libbz2-dev libicu-dev libfreetype-dev libjpeg-dev libpng-dev libwebp-dev && \
    docker-php-ext-configure gd --with-freetype --with-jpeg --with-webp && \
    docker-php-ext-install -j"$(nproc)" gd intl bz2 && \
    echo "post_max_size = 128M" >> /usr/local/etc/php/conf.d/upload-limits.ini && \
    echo "upload_max_filesize = 128M" >> /usr/local/etc/php/conf.d/upload-limits.ini

# Stage 2: Set permissions
FROM debian:trixie-slim AS app

WORKDIR /app
COPY . .
RUN find . -type f -exec chmod 660 '{}' + \
    && find . -type d -exec chmod 770 '{}' +

# Stage 3: Runtime
FROM php:8.5.14-apache
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
      libbz2-1.0 libicu76 libfreetype6 libjpeg62-turbo libpng16-16t64 libwebp7 && \
    apt-get upgrade -y --no-install-recommends && \
    apt-get clean && rm -rf /var/lib/apt/lists/*

COPY --from=build /usr/local/lib/php/extensions /usr/local/lib/php/extensions
COPY --from=build /usr/local/etc/php/conf.d /usr/local/etc/php/conf.d
COPY --from=composer:2.8 /usr/bin/composer /usr/bin/composer

WORKDIR /var/www/html
COPY --from=app --chown=www-data:www-data /app/ ./

EXPOSE 80
USER www-data
