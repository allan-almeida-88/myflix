FROM php:8.5.0-apache

ARG UID
ARG GID

RUN apt-get update && apt-get install -y \
    curl \
    git \
    libpq-dev \
    libmcrypt-dev \
    && docker-php-ext-install pdo pdo_pgsql

# RUN curl -sL https://deb.nodesource.com/setup_20.x | bash -
# RUN apt-get install -y nodejs

RUN curl -sL https://deb.nodesource.com/setup_22.x -o nodesource_setup.sh \
    && bash nodesource_setup.sh \
    && apt install nodejs -y

WORKDIR /var/www/html

COPY . /var/www/html

RUN curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer

RUN usermod -u ${UID} www-data
RUN groupmod -g ${GID} www-data

RUN chown ${UID}:${GID} /var/www

COPY .docker/php/apache-config.conf /etc/apache2/sites-available/000-default.conf

RUN a2enmod rewrite

USER www-data
