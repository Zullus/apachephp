FROM php:8.4-fpm-alpine

ENV COMPOSER_ALLOW_SUPERUSER=1

# Instalar dependências e extensões PHP
RUN apk add --no-cache \
    nginx \
    curl \
    git \
    zip \
    unzip \
    postgresql-dev \
    libzip-dev \
    libpng-dev \
    libjpeg-turbo-dev \
    freetype-dev \
    libxslt-dev \
    bzip2-dev \
    openldap-dev \
    libmemcached-dev \
    icu-dev \
    zlib-dev \
    rabbitmq-c-dev \
    openssl-dev \
    linux-headers \
    autoconf \
    g++ \
    make \
    && docker-php-ext-configure gd --with-freetype --with-jpeg \
    && docker-php-ext-install -j$(nproc) \
        bcmath \
        bz2 \
        calendar \
        exif \
        gd \
        intl \
        ldap \
        mysqli \
        opcache \
        pdo_mysql \
        pdo_pgsql \
        pgsql \
        soap \
        xsl \
        zip \
        sockets \
    && pecl install redis memcached xdebug mongodb amqp \
    && docker-php-ext-enable redis memcached xdebug mongodb amqp \
    && apk del autoconf g++ make

# Instalar Composer
RUN curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer

# Instalar AWS CLI
RUN apk add --no-cache aws-cli

# Instalar AWS SDK para PHP
RUN composer global require aws/aws-sdk-php && composer clear-cache

# Configurar Nginx
RUN mkdir -p /run/nginx && \
    mkdir -p /var/www/html && \
    chown -R nginx:nginx /var/www/html

COPY <<'EOF' /etc/nginx/http.d/default.conf
server {
    listen 80;
    server_name localhost;
    root /var/www/html;
    index index.php index.html;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass 127.0.0.1:9000;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\.ht {
        deny all;
    }
}
EOF

# Script de entrada
COPY <<'EOF' /usr/local/bin/docker-entrypoint.sh
#!/bin/sh
set -e

echo "🚀 Iniciando PHP 8.4 + Nginx (Alpine)"
echo "📦 Extensões PHP instaladas:"
php -m | grep -v "^\[" | sort

echo ""
echo "🔧 Ferramentas:"
echo "   - Composer: $(composer --version | head -n1)"
echo "   - AWS CLI: $(aws --version)"
echo ""

# Iniciar PHP-FPM em background
php-fpm -D

# Iniciar Nginx em foreground
exec nginx -g 'daemon off;'
EOF

RUN chmod +x /usr/local/bin/docker-entrypoint.sh

EXPOSE 80

CMD ["/usr/local/bin/docker-entrypoint.sh"]