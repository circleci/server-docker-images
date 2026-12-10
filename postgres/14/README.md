# postgres 14 (frozen)

This image is frozen. CI no longer builds, scans or publishes it, and it will not get patches.

It is built on Debian 11 (`buildpack-deps:bullseye`), which reached end-of-life on 2026-08-31, and its packages come from the frozen `archive.debian.org`. PostgreSQL 14 itself reached end-of-life in November 2026. We chose not to move it to Debian 12 (ONP-4183).

The published `server-postgres:14.x` tags (e.g. `server-postgres:14.22.4094-4922444`) stay in ACR and Docker Hub. Existing installs use them, and server 4.9+ uses them as the target of the 12→14 upgrade. Do not delete them.

Customers should upgrade to PostgreSQL 18. See [`postgres/18`](../18) and the [`upgrade_helpers/18`](../upgrade_helpers/18) `pg_upgrade` image. This directory stays as a record of what shipped.
