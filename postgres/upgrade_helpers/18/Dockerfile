# Build pg_partman 4.7.4 against PG 18. Only the extension files are copied to the final image.
FROM postgres:19-bookworm AS partman
# N.b., pinned to v4.x as v5.x dropped the 'daily' interval type, breaking existing migrations.
# Keep in sync with postgres/18/Dockerfile.
# renovate: datasource=github-tags depName=pgpartman/pg_partman extractVersion=^v(?<version>.+)$
ENV POSTGRESQL_PGPARTMAN_VERSION 4.7.4
# NO_BGW=1: pg_partman's SQL has no C functions, so pg_upgrade never needs pg_partman_bgw.so,
# and the temporary PG 18 server does not preload it.
RUN set -eux; \
	apt-get update; \
	apt-get install -y --no-install-recommends build-essential ca-certificates curl postgresql-server-dev-18; \
	curl -fsSL "https://github.com/pgpartman/pg_partman/archive/refs/tags/v${POSTGRESQL_PGPARTMAN_VERSION}.tar.gz" | tar -xz; \
	cd "pg_partman-${POSTGRESQL_PGPARTMAN_VERSION}"; \
	make NO_BGW=1 install DESTDIR=/out

FROM postgres:19-bookworm
RUN sed -i 's/$/ 12 14/' /etc/apt/sources.list.d/pgdg.list
RUN set -eux; apt-get update; apt-get upgrade -y; apt-get install -y --no-install-recommends postgresql-12='12.22-3.pgdg12+1' postgresql-14='14.25-1.pgdg12+1'; rm -rf /var/lib/apt/lists/*
COPY --from=partman /out/ /
# PGBINOLD and PGDATAOLD are intentionally not set: pass them at runtime for the cluster being upgraded.
ENV PGBINNEW /usr/lib/postgresql/18/bin
ENV PGDATANEW /var/lib/postgresql/18/data
RUN set -eux; mkdir -p "$PGDATANEW"; chown -R postgres:postgres /var/lib/postgresql
WORKDIR /var/lib/postgresql
COPY docker-upgrade /usr/local/bin/
ENTRYPOINT ["docker-upgrade"]
CMD ["pg_upgrade"]
