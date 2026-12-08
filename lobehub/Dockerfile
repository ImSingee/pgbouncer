# syntax=docker/dockerfile:1
#
# PgBouncer 1.26.1: the edoburu image with only /usr/bin/pgbouncer replaced
# by this fork's build (lobehub/README.md says what the fork changes and why).
# Everything else comes from the edoburu image unchanged: the postgres user
# (uid and gid 70), /entrypoint.sh, /etc/pgbouncer, psql, and the system CAs
# in /etc/ssl/certs/ca-certificates.crt.
#
# Built by .github/workflows/lobehub-image.yml; from the repository root:
#   docker buildx build -f lobehub/Dockerfile -t pgbouncer:lobehub --load .

# The same Alpine release as the edoburu image, so the binary needs the same
# sonames it ships (libevent-2.1.so.7, libssl.so.3, libcrypto.so.3, musl).
# The -dev packages are not pinned: Alpine drops superseded patch releases
# from its repository, so a pin would break the build. They may be a newer
# patch release of the same ABI than the base image's libraries; the -V run
# on the final image checks that, as musl binds every symbol at load.
ARG BUILD_IMAGE=alpine:3.24.2@sha256:294b683cb724975bec92580e1e685676bd4b50bda910ddb8c51d4cabeaec77e6
ARG BASE_IMAGE=edoburu/pgbouncer:v1.26.1-p0@sha256:488422e38cff912895d0d65d8963fcd306e6ac589a724398b6eb8e294e94d624

FROM ${BUILD_IMAGE} AS build
# Build tools only; the binary needs nothing beyond what the base image has.
RUN apk add --no-cache build-base meson ninja pkgconf libevent-dev openssl-dev
WORKDIR /src
COPY . .
# Matches edoburu's build: OpenSSL for TLS, libevent's evdns for DNS (no
# c-ares), no PAM, LDAP or systemd.
RUN meson setup build --buildtype=release \
      -Dopenssl=enabled -Devdns=true -Dcares=disabled \
      -Dpam=disabled -Dldap=disabled -Dsystemd=disabled \
 && meson compile -C build pgbouncer \
 && strip build/pgbouncer \
 && build/pgbouncer -V

FROM ${BASE_IMAGE}
COPY --from=build --chown=root:root --chmod=0755 /src/build/pgbouncer /usr/bin/pgbouncer
# Fails the build if the binary does not run on the base image's libraries.
RUN ["/usr/bin/pgbouncer", "-V"]
