FROM php:8.4-fpm

#Install xdebug
RUN pecl install xdebug-3.5.3 && docker-php-ext-enable xdebug

CMD ["php-fpm"]