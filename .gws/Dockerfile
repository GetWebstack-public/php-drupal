FROM drupal:10-php8.2-apache
WORKDIR /app
COPY web/ ./web/
# Point /var/www/html at /app/web so Apache serves the gws-file-sync'd web directory
RUN ln -sfn /app/web /var/www/html
# Disable opcache for dev so file-synced PHP changes take effect on the next request.
# zzz- prefix ensures this file is loaded LAST, after opcache-recommended.ini.
RUN { \
    echo "opcache.enable=0"; \
    echo "opcache.enable_cli=0"; \
    echo "opcache.validate_timestamps=1"; \
    echo "opcache.revalidate_freq=0"; \
    echo "realpath_cache_size=0"; \
    echo "realpath_cache_ttl=0"; \
} > /usr/local/etc/php/conf.d/zzz-dev.ini
EXPOSE 80
# Fix permissions on gws-file-sync'd files (written as root:root 600) so www-data can read them.
# Runs chmod once at startup and then every second in the background before handing off to Apache.
CMD ["/bin/sh", "-c", "chmod -R a+rX /app/web 2>/dev/null; { while true; do chmod -R a+rX /app/web 2>/dev/null; sleep 1; done; } & apache2-foreground"]
