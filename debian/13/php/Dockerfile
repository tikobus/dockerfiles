ARG BASE_DEBIAN_VERSION=13-slim
ARG PHP_VERSION=8.6.0

FROM ghcr.io/tikobus/debian:${BASE_DEBIAN_VERSION} AS build
ARG PHP_VERSION
ENV INSTALL_PATH=/usr/local/php
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        autoconf automake pkg-config build-essential \
        ca-certificates curl tar unzip xz-utils gettext \
        libxml2-dev libssl-dev libcurl4-openssl-dev libsqlite3-dev \
        libonig-dev libzip-dev libpng-dev libjpeg-dev libwebp-dev libfreetype-dev \
        libicu-dev libsodium-dev libargon2-dev libreadline-dev zlib1g-dev \
        libgmp-dev libpq-dev libxslt1-dev libtidy-dev \
        libevent-dev librdkafka-dev \
    && rm -rf /var/lib/apt/lists/*

RUN curl -O https://www.php.net/distributions/php-${PHP_VERSION}.tar.gz
RUN tar zxf php-${PHP_VERSION}.tar.gz
RUN cd php-${PHP_VERSION} \
    && ./configure --prefix=${INSTALL_PATH} \
    --with-curl --with-freetype --with-gettext --with-gmp --with-jpeg --with-webp --with-openssl --with-pear --with-readline --with-sodium --with-tidy --with-xsl --with-zip --with-zlib \
    --with-mysqli=mysqlnd --with-pdo-mysql=mysqlnd --with-pgsql --with-pdo-pgsql --with-sqlite3 --with-pdo-sqlite --with-password-argon2 \
    --enable-bcmath --enable-calendar --enable-exif --enable-embed --enable-fpm --enable-ftp --enable-gd --enable-intl --enable-mbstring --enable-mysqlnd --enable-opcache --enable-pcntl \
    --enable-shmop --enable-soap --enable-sockets --enable-sysvmsg --enable-sysvsem --enable-sysvshm
RUN cd php-${PHP_VERSION} && make -j"$(nproc)"
RUN cd php-${PHP_VERSION} && make install

# Install extensions with PIE (the official PHP extension installer, replaces PECL)
# ref: https://github.com/php/pie
RUN curl -sL https://github.com/php/pie/releases/download/1.5.5/pie.phar -o /pie.phar && chmod +x /pie.phar
# PIE does not pass -j to make, so parallelize via MAKEFLAGS
ENV MAKEFLAGS=-j4
# php.ini is configured manually below, so skip PIE's auto-enable to keep it deterministic.
# Each extension is best-effort: a failed build only emits a CI warning and the build
# continues, so one extension not yet compatible with this PHP version cannot break the image.
RUN ${INSTALL_PATH}/bin/php /pie.phar install --with-php-config=${INSTALL_PATH}/bin/php-config --skip-enable-extension phpredis/phpredis:6.3.0 \
    || echo "::warning::phpredis/phpredis:6.3.0 build failed, skipped"
RUN ${INSTALL_PATH}/bin/php /pie.phar install --with-php-config=${INSTALL_PATH}/bin/php-config --skip-enable-extension osmanov/pecl-event:3.2.0 \
    || echo "::warning::osmanov/pecl-event:3.2.0 build failed, skipped"
RUN ${INSTALL_PATH}/bin/php /pie.phar install --with-php-config=${INSTALL_PATH}/bin/php-config --skip-enable-extension apcu/apcu:5.1.28 \
    || echo "::warning::apcu/apcu:5.1.28 build failed, skipped"
RUN ${INSTALL_PATH}/bin/php /pie.phar install --with-php-config=${INSTALL_PATH}/bin/php-config --skip-enable-extension rdkafka/rdkafka:6.0.5 \
    || echo "::warning::rdkafka/rdkafka:6.0.5 build failed, skipped"

RUN cd ${INSTALL_PATH} && strip bin/php && strip bin/php-cgi && strip bin/phpdbg && strip sbin/php-fpm && strip lib/libphp.so
RUN strip ${INSTALL_PATH}/lib/php/extensions/no-debug-non-zts-*/*.so || echo "::warning::strip on extension .so files failed, skipped"
RUN cd ${INSTALL_PATH}/etc && cp php-fpm.conf.default php-fpm.conf && cp php-fpm.d/www.conf.default php-fpm.d/www.conf
RUN cp php-${PHP_VERSION}/php.ini-production ${INSTALL_PATH}/lib/php.ini
RUN sed -i 's/;date.timezone =/date.timezone = PRC/g' ${INSTALL_PATH}/lib/php.ini
RUN sed -i 's/expose_php = On/expose_php = Off/g' ${INSTALL_PATH}/lib/php.ini
RUN sed -i 's/;pid = run/pid = run/g' ${INSTALL_PATH}/etc/php-fpm.conf
RUN sed -i "s/listen = 127.0.0.1:9000/listen = 0.0.0.0:9000/" ${INSTALL_PATH}/etc/php-fpm.d/www.conf
# All extensions are installed but disabled by default: only commented-out
# entries are appended to php.ini. Uncomment the "extension = ..." line to
# enable an extension. An entry is only added when the .so actually exists,
# so php.ini stays clean when an extension build is skipped.
RUN ls ${INSTALL_PATH}/lib/php/extensions/*/opcache.so >/dev/null 2>&1 \
    && printf '\n[Opcache]\n;zend_extension = opcache.so\n;opcache.enable = 1\n;opcache.enable_cli = 1\n' >> ${INSTALL_PATH}/lib/php.ini \
    || echo "::warning::opcache.so not built, ini entry skipped"
RUN ls ${INSTALL_PATH}/lib/php/extensions/*/redis.so >/dev/null 2>&1 \
    && printf '\n[Redis]\n;extension = redis.so\n' >> ${INSTALL_PATH}/lib/php.ini \
    || echo "::warning::redis.so not built, ini entry skipped"
RUN ls ${INSTALL_PATH}/lib/php/extensions/*/event.so >/dev/null 2>&1 \
    && printf '\n[Event]\n;extension = event.so\n' >> ${INSTALL_PATH}/lib/php.ini \
    || echo "::warning::event.so not built, ini entry skipped"
RUN ls ${INSTALL_PATH}/lib/php/extensions/*/apcu.so >/dev/null 2>&1 \
    && printf '\n[Apcu]\n;extension = apcu.so\n' >> ${INSTALL_PATH}/lib/php.ini \
    || echo "::warning::apcu.so not built, ini entry skipped"
RUN ls ${INSTALL_PATH}/lib/php/extensions/*/rdkafka.so >/dev/null 2>&1 \
    && printf '\n[Rdkafka]\n;extension = rdkafka.so\n' >> ${INSTALL_PATH}/lib/php.ini \
    || echo "::warning::rdkafka.so not built, ini entry skipped"

# Install Composer
RUN ${INSTALL_PATH}/bin/php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');" \
  && ${INSTALL_PATH}/bin/php -r "if (hash_file('SHA384', 'composer-setup.php') === rtrim(file_get_contents('https://composer.github.io/installer.sig'))) { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;" \
  && ${INSTALL_PATH}/bin/php composer-setup.php \
  && ${INSTALL_PATH}/bin/php -r "unlink('composer-setup.php');" \
  && mv composer.phar /composer && chmod +x /composer

# 参考 docker-debian-php-arm64.yml 的做法,用 dpkg-shlibdeps 从编译产物自动推导运行时依赖,
# 避免手写依赖列表随 Debian 版本漂移而失效(如 t64 包名变更)
RUN mkdir -p /tmp/dsd/debian && touch /tmp/dsd/debian/control \
    && cd /tmp/dsd \
    && dpkg-shlibdeps -O \
        -e${INSTALL_PATH}/bin/php -e${INSTALL_PATH}/bin/php-cgi -e${INSTALL_PATH}/bin/phpdbg -e${INSTALL_PATH}/sbin/php-fpm \
        $(ls ${INSTALL_PATH}/lib/php/extensions/*/*.so 2>/dev/null | sed 's/^/-e/') 2>/dev/null \
        | sed -e 's/^shlibs:Depends=//' -e 's/([^)]*)//g' -e 's/,//g' | tr ' ' '\n' | grep -v '^$' | sort -u > /deps.txt
RUN cat /deps.txt

FROM ghcr.io/tikobus/debian:${BASE_DEBIAN_VERSION}
COPY --from=build /deps.txt /tmp/deps.txt
RUN apt-get update \
    && xargs -r apt-get install -y --no-install-recommends < /tmp/deps.txt \
    && rm -rf /var/lib/apt/lists/* /tmp/deps.txt
ENV INSTALL_PATH=/usr/local/php
COPY --from=build ${INSTALL_PATH} ${INSTALL_PATH}
COPY --from=build /composer /usr/local/bin/composer
COPY --from=build /pie.phar /usr/local/bin/pie
ENV PATH=${INSTALL_PATH}/bin/:${INSTALL_PATH}/sbin/:$PATH
CMD [ "php-fpm", "-F" ]
