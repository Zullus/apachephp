FROM php:8.6-apache

ENV DEBIAN_FRONTEND=noninteractive \
    COMPOSER_ALLOW_SUPERUSER=1 \
    TZ=America/Sao_Paulo

ADD https://github.com/mlocati/docker-php-extension-installer/releases/latest/download/install-php-extensions /usr/local/bin/

RUN ln -snf "/usr/share/zoneinfo/$TZ" /etc/localtime \
    && echo "$TZ" > /etc/timezone \
    && chmod +x /usr/local/bin/install-php-extensions \
    && apt-get update \
    && apt-get install -y --no-install-recommends \
        curl \
        git \
        zip \
        unzip \
        openssl \
        libbz2-dev \
        libfreetype6-dev \
        libjpeg62-turbo-dev \
        libpng-dev \
        libwebp-dev \
        libxpm-dev \
        libicu-dev \
        libldap2-dev \
        libpq-dev \
        libssl-dev \
        libxslt1-dev \
        libzip-dev \
        librabbitmq-dev \
        zlib1g-dev \
    && docker-php-ext-configure gd --with-freetype --with-jpeg --with-webp \
    && docker-php-ext-install -j"$(nproc)" \
        bcmath \
        bz2 \
        calendar \
        exif \
        gd \
        intl \
        ldap \
        mysqli \
        pdo_mysql \
        pdo_pgsql \
        pgsql \
        soap \
        sockets \
        xsl \
        zip \
    && rm -rf /var/lib/apt/lists/*

# PHP 8.6 requires the Redis prerelease and a compatible Xdebug source revision.
RUN curl -fsSLo /tmp/install-pear.phar https://raw.githubusercontent.com/pear/pearweb_phars/master/install-pear-nozlib.phar \
    && php -n -dshort_open_tag=0 -dopen_basedir= -derror_reporting=1803 -dmemory_limit=-1 \
        /tmp/install-pear.phar -d /usr/local/lib/php -b /usr/local/bin \
    && rm -f /tmp/install-pear.phar \
    && install-php-extensions redis-6.4.0RC3 mongodb amqp \
    && rm -rf /var/lib/apt/lists/*

RUN mkdir -p /tmp/xdebug \
    && curl -fsSL https://github.com/xdebug/xdebug/archive/61a5212380bbd6f4f173ac4b869ba43fc8f5168f.tar.gz \
        | tar -xz --strip-components=1 -C /tmp/xdebug \
    && cd /tmp/xdebug \
    && phpize \
    && ./configure --enable-xdebug \
    && make -j2 \
    && make install \
    && docker-php-ext-enable xdebug \
    && rm -rf /tmp/xdebug \
    && rm -rf /var/lib/apt/lists/*

COPY --from=composer:2 /usr/bin/composer /usr/local/bin/composer
COPY php.ini /usr/local/etc/php/conf.d/99-development.ini
COPY default-ssl.conf /etc/apache2/sites-available/default-ssl.conf

ARG TARGETARCH
RUN if [ "$TARGETARCH" = "arm64" ]; then AWS_ARCH=aarch64; else AWS_ARCH=x86_64; fi \
    && curl -fsSLo /tmp/awscliv2.zip "https://awscli.amazonaws.com/awscli-exe-linux-${AWS_ARCH}.zip" \
    && unzip -q /tmp/awscliv2.zip -d /tmp \
    && /tmp/aws/install \
    && rm -rf /tmp/aws /tmp/awscliv2.zip \
    && composer global require aws/aws-sdk-php \
    && composer clear-cache \
    && mkdir -p /tmp/xdebug \
    && chown www-data:www-data /tmp/xdebug \
    && openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
        -keyout /etc/ssl/private/apache-selfsigned.key \
        -out /etc/ssl/certs/apache-selfsigned.crt \
        -subj "/C=BR/ST=Sao Paulo/L=Sao Paulo/O=Development/CN=localhost" \
    && a2enmod rewrite headers ssl \
    && a2ensite default-ssl

WORKDIR /var/www/html

EXPOSE 80 443

CMD ["apache2-foreground"]
