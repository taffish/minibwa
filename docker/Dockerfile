# Debian 12-slim multi-platform index. Recheck both native manifests before
# changing this pin. APT uses signed Bookworm metadata and package hashes.
# Package revisions can move. Recheck the build and runtime inventories when
# rebuilding. If a mirror fails, retry the official service without bypassing
# signature, TLS or hash checks.
FROM debian:12-slim@sha256:8fc23199a66929a35c183c2592c022cd5a99f07fd512fc0e1b9cee4b7329fe2c AS base

FROM base AS build
RUN apt-get -o Acquire::Retries=3 update \
 && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
      bzip2 ca-certificates curl gcc libc6-dev make zlib1g-dev \
 && rm -rf /var/lib/apt/lists/*

# Official lh3/minibwa v0.7 source asset, commit d6d9f87d300908622306382cbe17d5ffd2879d2f.
# A changed or missing asset calls for review against that commit and a
# verified copy of the same release. Do not substitute the x86 binary.
WORKDIR /build
RUN set -eu; \
    curl -fSL --retry 4 --proto '=https' --proto-redir '=https' \
      https://github.com/lh3/minibwa/releases/download/v0.7/minibwa-0.7.tar.bz2 \
      -o minibwa-0.7.tar.bz2; \
    echo 'ea5f974a03fbd5f5dd3c7d4323d6e63917c440d26767bf649d008cebb96c7701  minibwa-0.7.tar.bz2' | sha256sum -c -; \
    tar --exclude='minibwa-0.7/test' -xjf minibwa-0.7.tar.bz2; \
    test ! -e minibwa-0.7/test; \
    tar -czf source.tar.gz minibwa-0.7; \
    make -C minibwa-0.7 -j2; \
    test -s minibwa-0.7/mimalloc.o; \
    test -s minibwa-0.7/bwtgen.o; \
    install -D -m 0755 minibwa-0.7/minibwa /stage/bin/minibwa; \
    install -d -m 0755 /stage/share/doc/minibwa; \
    install -m 0644 source.tar.gz minibwa-0.7/LICENSE.txt \
      /usr/share/common-licenses/GPL-2 /usr/share/common-licenses/GPL-3 \
      /usr/share/common-licenses/Apache-2.0 /stage/share/doc/minibwa/
COPY docker/NOTICE docker/Dockerfile /build/
RUN install -m 0644 NOTICE Dockerfile /stage/share/doc/minibwa/

FROM base
RUN apt-get -o Acquire::Retries=3 update \
 && apt-get -o Acquire::Retries=3 install -y --no-install-recommends libgomp1 zlib1g \
 && rm -rf /var/lib/apt/lists/*
COPY --from=build /stage/ /usr/local/
ENV TAFFISH_ENV=TAFFISH TAFFISH_NAME=minibwa
RUN set -eu; \
    test "$(minibwa version)" = 0.7-r421; \
    minibwa genraw --help | grep -F 'Usage: minibwa genraw'; \
    minibwa index --help | grep -F 'number of threads'; \
    test -r /usr/local/share/doc/minibwa/source.tar.gz; \
    d=$(mktemp -d); \
    printf '>box\nACGTACGTACGTACGTACGTACGTACGTACGT\n' > "$d/in.fa"; \
    minibwa index -t1 "$d/in.fa" "$d/toy"; \
    test -s "$d/toy.mbw"; \
    minibwa getref "$d/toy.l2b" > "$d/out.fa"; \
    cmp "$d/in.fa" "$d/out.fa"; \
    rm -r "$d"
