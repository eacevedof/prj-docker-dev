# https://hub.docker.com/_/php — 8.6.1 última estable (8.6 aún en RC)
FROM php:8.6.1-fpm

RUN apt-get update \
    && apt-get -y install --no-install-recommends \
    -y jq vim wget unzip ca-certificates cron procps moreutils procps bsdmainutils build-essential git bash-completion libtool

RUN apt-get install -y --no-install-recommends \
       ghostscript zip msmtp libicu-dev libonig-dev libzip-dev \
       zlib1g-dev \
       libpng-dev \
       unzip \
       git \
       curl \
       msmtp \
       msmtp-mta \
    && docker-php-ext-install  pdo pdo_mysql mysqli intl mbstring zip bcmath gd

# opcache: desde PHP 8.6.1 viene compilado dentro (no se instala como extensión)

# Install Xdebug
RUN --mount=type=bind,from=ghcr.io/php/pie:bin,source=/pie,target=/usr/local/bin/pie \
    pie install --no-cache "xdebug/xdebug:3.6.0alpha1"

# Set environment variables for Composer
ENV COMPOSER_ALLOW_SUPERUSER=1 \
    COMPOSER_HOME=/composer

# Install Composer
RUN curl -sS https://getcomposer.org/installer -o /tmp/composer-setup.php \
    && php /tmp/composer-setup.php --install-dir=/usr/local/bin --filename=composer \
    && rm /tmp/composer-setup.php

RUN composer --version

COPY ./xdebug-8.6.ini /usr/local/etc/php/conf.d
COPY ./php-8.6.ini /usr/local/etc/php/conf.d
COPY ./mail.ini /usr/local/etc/php/conf.d
COPY ./msmtprc /etc

RUN touch /tmp/xdebug.log \
    && chmod 777 /tmp/xdebug.log

RUN mv /root/.bashrc /root/.bashrc.bak
COPY ./.bashrc /root/.bashrc
RUN sed -i 's/\r$//' /root/.bashrc