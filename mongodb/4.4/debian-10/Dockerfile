# Copyright VMware, Inc.
# SPDX-License-Identifier: APACHE-2.0
# Modifications copyright (C) 2026 Circle Internet Services, Inc.

# The MongoDB 4.4 image Server 4.9 ships by default. Only the MongoDB server
# binaries are replaced, so paths, scripts and bundled tools stay the same.
FROM docker.io/circleci/server-mongodb:4.4.15-debian-10-r8@sha256:916202d7af766dd88c2fff63bf711162c9d708ac7a3ffccd2aa812e3f03ae209

ARG MONGODB_VERSION=4.4.32

USER 0
SHELL ["/bin/bash", "-o", "errexit", "-o", "nounset", "-o", "pipefail", "-c"]

# Buster has moved to archive.debian.org
RUN sed -i 's|http://deb.debian.org/debian|http://archive.debian.org/debian|; s|http://security.debian.org/|http://archive.debian.org/debian-security/|' /etc/apt/sources.list && \
    apt-get update && apt-get upgrade -y && \
    apt-get clean && rm -rf /var/lib/apt/lists /var/cache/apt/archives

RUN mkdir -p /tmp/downloads && cd /tmp/downloads && \
    curl -fsSL -o mongodb.tgz https://fastdl.mongodb.org/linux/mongodb-linux-x86_64-debian10-${MONGODB_VERSION}.tgz && \
    tar -xzf mongodb.tgz && \
    cp mongodb-linux-*/bin/* /opt/bitnami/mongodb/bin/ && \
    cd / && rm -rf /tmp/downloads && \
    sed -i "s/\"version\": \"4.4.15-1\"/\"version\": \"${MONGODB_VERSION}\"/" /opt/bitnami/.bitnami_components.json

# Distrust the two roots that the compromised eMudhra intermediates chain to
# (CVE-2026-111943). TLS clients here do not check revocation by default, so
# the CA revoking the intermediates is not enough. The build fails if either
# root is still present.
RUN set -eu; \
    for cert in Comodo_AAA_Services_root emSign_ECC_Root_CA_-_G3; do \
      sed -i "s|^mozilla/${cert}.crt$|!mozilla/${cert}.crt|" /etc/ca-certificates.conf; \
    done; \
    update-ca-certificates --fresh; \
    for cert in Comodo_AAA_Services_root emSign_ECC_Root_CA_-_G3; do \
      test ! -e "/etc/ssl/certs/${cert}.pem"; \
    done

ENV APP_VERSION="${MONGODB_VERSION}"

USER 1001
