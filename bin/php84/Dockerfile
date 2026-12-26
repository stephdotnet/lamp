# bin/php82 en PHP 8.4 : mod_php + prefork, memes extensions. Pour les applis
# qui demandent PHP >= 8.3 (Laravel 13) ; bin/php82 reste l'image par defaut du
# webserver. Une modif de l'une est a reporter dans l'autre.
#
# Debian 12 "bookworm", meme raison que bin/php82 : pas de -buster (EOL).
# Version de PHP figee, meme raison que bin/php82 : a remonter a la main a
# chaque release de securite, en meme temps que la 8.2.
FROM php:8.4.28-apache-bookworm

# Surpresses debconf complaints of trying to install apt packages interactively
# https://github.com/moby/moby/issues/4032#issuecomment-192327844

ARG DEBIAN_FRONTEND=noninteractive

# Update
RUN apt-get -y update --fix-missing && \
    apt-get upgrade -y && \
    apt-get --no-install-recommends install -y apt-utils && \
    rm -rf /var/lib/apt/lists/*

# Install useful tools and install important libaries
RUN apt-get -y update && \
    apt-get -y --no-install-recommends install nano wget \
    dialog \
    libsqlite3-dev \
    libsqlite3-0 && \
    apt-get -y --no-install-recommends install default-mysql-client \
    zlib1g-dev \
    libzip-dev \
    libicu-dev && \
    apt-get -y --no-install-recommends install --fix-missing apt-utils \
    build-essential \
    git \
    curl \
    libonig-dev && \
    apt-get install -y iputils-ping && \
    apt-get install -y libgmp-dev && \
    apt-get install -y libxslt-dev && \
    apt-get -y --no-install-recommends install --fix-missing libcurl4 \
    libcurl4-openssl-dev \
    zip \
    openssl && \
    rm -rf /var/lib/apt/lists/* && \
    curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer

# Install redis
# 6.x : la 5.3.3 de bin/php82 ne compile plus en 8.4 (standard/php_random.h
# supprime)
RUN pecl install redis-6.3.0 && \
    docker-php-ext-enable redis

# Install pcov
RUN pecl install pcov && docker-php-ext-enable pcov

# Install imagick
RUN apt-get update && \
    apt-get -y --no-install-recommends install --fix-missing libmagickwand-dev && \
    rm -rf /var/lib/apt/lists/*

# Tag 3.8.1. Le commit de bin/php82 (2022, avant la 3.7.0) compile en 8.4 mais
# appelle php_strtolower, supprime en 8.4 : lire $imagick->format tue le
# processus PHP (undefined symbol).
# https://github.com/Imagick/imagick
ARG IMAGICK_COMMIT="70087bab33eab913e99ac77d64d04d1a2fd0b7b0"

RUN cd /usr/local/src && \
    git clone https://github.com/Imagick/imagick && \
    cd imagick && \
    git checkout ${IMAGICK_COMMIT} && \
    phpize && \
    ./configure && \
    make && \
    make install && \
    cd .. && \
    rm -rf imagick && \
    docker-php-ext-enable imagick

# Other PHP8 Extensions

RUN docker-php-ext-install pdo_mysql && \
    docker-php-ext-install pdo_sqlite && \
    docker-php-ext-install bcmath && \
    docker-php-ext-install mysqli && \
    docker-php-ext-install curl && \
    docker-php-ext-install zip && \
    docker-php-ext-install -j$(nproc) intl && \
    docker-php-ext-install mbstring && \
    docker-php-ext-install gettext && \
    docker-php-ext-install calendar && \
    docker-php-ext-install exif && \
    docker-php-ext-install xsl && \
    docker-php-ext-install gmp && \
    docker-php-ext-install pcntl


# Install Freetype
RUN apt-get -y update && \
    apt-get --no-install-recommends install -y libfreetype6-dev \
    libjpeg62-turbo-dev \
    libpng-dev && \
    rm -rf /var/lib/apt/lists/* && \
    docker-php-ext-configure gd --enable-gd --with-freetype --with-jpeg && \
    docker-php-ext-install gd

# Insure an SSL directory exists
RUN mkdir -p /etc/apache2/ssl

# Enable SSL support
RUN a2enmod ssl && a2enmod rewrite

# Enable apache modules
# proxy/proxy_wstunnel: reverse-proxy websocket (Laravel Reverb & co)
# expires/deflate: cache et compression des assets statiques cote origine
# macro: factorise les vhosts (cf. templates/vhosts/prod.conf.example)
RUN a2enmod rewrite headers proxy proxy_http proxy_wstunnel expires deflate macro

# DocumentRoot du vhost catch-all :80. Doit exister et rester vide : c'est ce
# qui empeche Apache de retomber sur /var/www/html et de servir toute
# l'arborescence de www/ en clair.
RUN mkdir -p /var/www/empty

# Install certbot
RUN apt-get update && \
    apt-get install -y certbot python3-certbot-apache && apt-get clean && rm -rf /var/lib/apt/lists/*

# Cleanup
RUN rm -rf /usr/src/*
