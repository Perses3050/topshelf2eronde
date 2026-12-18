FROM php:8.3-apache

# PHP-extensie om met MariaDB/MySQL te praten
RUN docker-php-ext-install pdo pdo_mysql

# Toegestane uploadgrootte (foto's)
COPY php.ini /usr/local/etc/php/conf.d/uploads.ini

# Beveiliging: in de uploads-map wordt nooit PHP uitgevoerd
COPY uploads-beveiliging.conf /etc/apache2/conf-available/uploads-beveiliging.conf
RUN a2enconf uploads-beveiliging

# Zorg dat de uploads-map bestaat en beschrijfbaar is, en start Apache
CMD ["sh", "-c", "mkdir -p /var/www/html/uploads && chmod 777 /var/www/html/uploads && apache2-foreground"]
