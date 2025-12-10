FROM php:8.4-fpm-alpine

ENV COMPOSER_ALLOW_SUPERUSER=1

# Instalar dependências de produção
RUN apk add --no-cache \
    nginx \
    postgresql-dev \
    libzip-dev \
    libpng-dev \
    libjpeg-turbo-dev \
    freetype-dev \
    libxslt-dev \
    icu-dev \
    linux-headers \
    && docker-php-ext-configure gd --with-freetype --with-jpeg \
    && docker-php-ext-install -j$(nproc) \
        bcmath \
        exif \
        gd \
        intl \
        mysqli \
        opcache \
        pdo_mysql \
        pdo_pgsql \
        pgsql \
        zip \
        sockets \
    && apk del linux-headers

# Instalar Composer
RUN curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer

# Instalar Monolog via Composer (globalmente)
RUN composer global require monolog/monolog \
    && composer clear-cache

# Configurações PHP otimizadas para produção
RUN { \
    echo 'opcache.enable=1'; \
    echo 'opcache.memory_consumption=256'; \
    echo 'opcache.interned_strings_buffer=16'; \
    echo 'opcache.max_accelerated_files=10000'; \
    echo 'opcache.validate_timestamps=0'; \
    echo 'opcache.save_comments=1'; \
    echo 'opcache.fast_shutdown=1'; \
    echo 'realpath_cache_size=4096K'; \
    echo 'realpath_cache_ttl=600'; \
    echo 'expose_php=Off'; \
    echo 'display_errors=Off'; \
    echo 'log_errors=On'; \
    echo 'error_log=/var/log/php_errors.log'; \
    echo 'memory_limit=512M'; \
    echo 'max_execution_time=60'; \
    echo 'upload_max_filesize=20M'; \
    echo 'post_max_size=20M'; \
} > /usr/local/etc/php/conf.d/production.ini

# Configurar New Relic
RUN { \
    echo 'newrelic.enabled=true'; \
    echo 'newrelic.appname="${NEW_RELIC_APP_NAME}"'; \
    echo 'newrelic.license="${NEW_RELIC_LICENSE_KEY}"'; \
    echo 'newrelic.logfile="/var/log/newrelic-php-agent.log"'; \
    echo 'newrelic.loglevel="info"'; \
    echo 'newrelic.distributed_tracing_enabled=true'; \
    echo 'newrelic.transaction_tracer.enabled=true'; \
} > /usr/local/etc/php/conf.d/newrelic.ini

# Configurar Nginx otimizado
RUN mkdir -p /run/nginx /var/www/html /var/cache/nginx && \
    chown -R nginx:nginx /var/www/html /var/cache/nginx

COPY <<'EOF' /etc/nginx/nginx.conf
user nginx;
worker_processes auto;
error_log /var/log/nginx/error.log warn;
pid /run/nginx/nginx.pid;

events {
    worker_connections 1024;
    use epoll;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    log_format main '$remote_addr - $remote_user [$time_local] "$request" '
                    '$status $body_bytes_sent "$http_referer" '
                    '"$http_user_agent" "$http_x_forwarded_for"';

    access_log /var/log/nginx/access.log main;

    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    keepalive_timeout 65;
    types_hash_max_size 2048;
    server_tokens off;

    gzip on;
    gzip_vary on;
    gzip_proxied any;
    gzip_comp_level 6;
    gzip_types text/plain text/css text/xml text/javascript 
               application/json application/javascript application/xml+rss 
               application/rss+xml font/truetype font/opentype 
               application/vnd.ms-fontobject image/svg+xml;

    include /etc/nginx/http.d/*.conf;
}
EOF

COPY <<'EOF' /etc/nginx/http.d/default.conf
server {
    listen 80;
    server_name _;
    root /var/www/html;
    index index.php index.html;

    client_max_body_size 20M;
    
    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass 127.0.0.1:9000;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_buffers 16 16k;
        fastcgi_buffer_size 32k;
        include fastcgi_params;
    }

    location ~* \.(jpg|jpeg|png|gif|ico|css|js|svg|woff|woff2|ttf|eot)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    location ~ /\.(?!well-known).* {
        deny all;
    }
}
EOF

# Script de entrada otimizado
COPY <<'EOF' /usr/local/bin/docker-entrypoint.sh
#!/bin/sh
set -e

echo "🚀 Iniciando PHP 8.4 + Nginx (Produção)"
echo "📊 New Relic: $(php -r 'echo extension_loaded("newrelic") ? "Ativo" : "Inativo";')"

# Criar diretório de logs se não existir
mkdir -p /var/log

# Iniciar PHP-FPM em background
php-fpm -D

# Iniciar Nginx em foreground
exec nginx -g 'daemon off;'
EOF

RUN chmod +x /usr/local/bin/docker-entrypoint.sh

# Usuário não-root para segurança
USER nginx

EXPOSE 80

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD wget --no-verbose --tries=1 --spider http://localhost/ || exit 1

CMD ["/usr/local/bin/docker-entrypoint.sh"]