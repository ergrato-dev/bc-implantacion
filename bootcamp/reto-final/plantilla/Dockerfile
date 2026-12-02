# Imagen de tu sistema: la app de referencia más las migraciones de tu dominio.
# Construir: docker compose build app
FROM __BASE__

COPY migraciones/ __DESTINO__

ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}
