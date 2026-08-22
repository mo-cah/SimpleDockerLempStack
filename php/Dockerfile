# syntax=docker/dockerfile:1
FROM amd64/php:8.4-fpm-alpine3.21

ADD --chmod=0755 https://github.com/mlocati/docker-php-extension-installer/releases/latest/download/install-php-extensions /usr/local/bin/

# This will make our intermediate layer with our alpine php
# with mysqli
RUN docker-php-source extract mysqli && \
	docker-php-ext-install mysqli &&    \
    docker-php-ext-enable mysqli &&     \
    docker-php-source delete mysqli     