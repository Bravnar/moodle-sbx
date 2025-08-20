FROM php:8.1.29-apache

RUN a2enmod rewrite headers

RUN apt-get update && apt-get install -y \
    libxml2-dev \
    libpng-dev \
    libjpeg-dev \
    libicu-dev \
    libsodium-dev \
    libpq-dev \
    libzip-dev \
&& docker-php-ext-configure gd --with-jpeg \
&& docker-php-ext-install -j"$(nproc)" soap gd intl sodium pdo pdo_pgsql pgsql zip exif opcache \
&& rm -rf /var/lib/apt/lists/*

COPY php.ini /usr/local/etc/php/conf.d/zz-moodle.ini

WORKDIR /var/www/html