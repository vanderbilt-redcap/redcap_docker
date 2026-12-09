# Use an official PHP image with Apache as the base image.
FROM thecodingmachine/php:8.2.28-v4-apache
USER root

# Install system dependencies. We want MySQL CLI so we can communicate with container on socket via Docker from outside.
RUN apt-get update && \
    apt-get install -y --no-install-recommends default-mysql-client dos2unix vim-tiny ssmtp ghostscript

# Configure sSMTP to send to Mailhog
RUN echo mailhub=mailhog:1025 >> /etc/ssmtp/ssmtp.conf

# Disable thecodingmachine's default xdebug config so it doesn't override ours
RUN sed -i 's/ echo "xdebug/ \/\/echo "xdebug/g' /usr/local/bin/generate_conf.php

# Allow ImageMagick to read PDF files as required on the REDCap Configuration Check page
RUN sed -i 's|<policy domain="coder" rights="none" pattern="PDF" />|<policy domain="coder" rights="read" pattern="PDF" />|' /etc/ImageMagick-6/policy.xml

# php.ini changes
ARG PHP_INI_PATH="/usr/lib/php/8.2/php.ini-production"
RUN echo "post_max_size = 100M" >> ${PHP_INI_PATH} && \
    echo "upload_max_filesize = 100M" >> ${PHP_INI_PATH} && \
    echo "xdebug.mode=coverage" >> ${PHP_INI_PATH} && \
    echo "xdebug.coverage_enable=1" >> ${PHP_INI_PATH} && \
    echo "xdebug.coverage_output_dir=/var/www/html/coverage/" >> ${PHP_INI_PATH} && \
    echo "memory_limit=512M" >> ${PHP_INI_PATH} && \
    echo "auto_prepend_file	=/var/www/html/save-code-coverage.php" >> ${PHP_INI_PATH} && \
    echo "xdebug.client_host=host.docker.internal" >> ${PHP_INI_PATH}

# Make vim-tiny behave more like vim
RUN echo -e "set backspace=indent,eol,start\nset nocompatible" >> /root/.vimrc

# Make the default shell work better
RUN ln -sf /bin/bash /bin/sh

# Set up the entrypoint
COPY ./docker-entrypoint.sh /docker-entrypoint.sh
RUN dos2unix /docker-entrypoint.sh # Required when running on Windows with autocrlf enabled
RUN chmod +x /docker-entrypoint.sh

# Configure Apache for non-privileged ports to accommodate rootless container managers
# NOTE: this CANNOT be done in docker-entrypoint.sh as failures prevent running
RUN sed -i 's/^Listen 80/Listen 8080/' /etc/apache2/ports.conf && \
    sed -i 's/:80>/:8080>/g' /etc/apache2/sites-enabled/*.conf && \
    sed -i 's/:80>/:8080>/g' /etc/apache2/sites-available/*.conf

# Mend traceability labels
LABEL io.mend.image.dockerfile.path=main/app/Dockerfile
LABEL org.opencontainers.image.source=https://github.com/vanderbilt-redcap/redcap_docker

# Start Apache web server.
CMD ["/docker-entrypoint.sh"]
