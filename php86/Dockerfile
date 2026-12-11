FROM rockylinux/rockylinux:10.0

SHELL ["/bin/bash", "-c"]

# the default of 3 parallel downloads lets a single slow file stall dnf
RUN echo 'max_parallel_downloads=10' >> /etc/dnf/dnf.conf

RUN dnf upgrade -y --refresh

RUN dnf install -y epel-release https://rpms.remirepo.net/enterprise/remi-release-10.rpm

RUN dnf install -y --nobest \
    git \
    glibc-langpack-de \
    langpacks-de \
    nmap-ncat \
    php86-php-ast \
    php86-php-bcmath \
    php86-php-cli \
    php86-php-devel \
    php86-php-intl \
    php86-php-mbstring \
    php86-php-opcache \
    php86-php-pecl-apcu \
    php86-php-pecl-memcached \
    php86-php-pecl-mongodb2 \
    php86-php-pecl-redis \
    #php86-php-pecl-swoole6 \
    php86-php-pecl-xdebug3 \
    php86-php-pecl-zip \
    php86-php-pgsql \
    php86-php-sodium \
    php86-php-xml \
    procps-ng \
    sudo \
    supervisor \
    unzip \
    vim \
    zsh

RUN ln -sf /usr/bin/php86 /usr/bin/php \
    && echo "apc.enable_cli=On" >> /etc/opt/remi/php86/php.d/40-apcu.ini \
    && echo "xdebug.mode=coverage" >> /etc/opt/remi/php86/php.d/15-xdebug.ini \
    && echo 'memory_limit=256M' >> /etc/opt/remi/php86/php.ini

ENV TZ=Europe/Zurich

RUN echo "LANG=de_CH.UTF-8" > /etc/locale.conf \
    && cp -f /usr/share/zoneinfo/${TZ} /etc/localtime

RUN curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/bin --filename=composer

COPY entrypoint.sh /entrypoint.sh

ENTRYPOINT ["/entrypoint.sh"]
