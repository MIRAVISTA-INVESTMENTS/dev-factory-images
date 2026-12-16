FROM debian:trixie-slim

LABEL org.opencontainers.image.source="https://github.com/MIRAVISTA-INVESTMENTS/dev-factory-images"
LABEL org.opencontainers.image.description="Software Factory build image: Debian Trixie, system libraries and mise"

RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      build-essential cmake pkg-config curl ca-certificates git \
 && rm -rf /var/lib/apt/lists/*

# mise release, at least two days old. The installer verifies its checksum.
ARG MISE_VERSION=v2026.12.7

# Downloaded to a file first: in a pipe a failed download would go unnoticed.
# Behind a proxy that re-signs HTTPS, pass its CA bundle: --secret id=ca,src=<file>.
# The bundle is not kept in the image.
RUN --mount=type=secret,id=ca \
    if [ -s /run/secrets/ca ]; then export SSL_CERT_FILE=/run/secrets/ca CURL_CA_BUNDLE=/run/secrets/ca; fi \
 && curl -fsSL https://mise.run -o /tmp/mise-install.sh \
 && MISE_VERSION="$MISE_VERSION" MISE_INSTALL_PATH=/usr/local/bin/mise sh /tmp/mise-install.sh \
 && rm /tmp/mise-install.sh

# Tools and the Cargo and Go caches live in /tools, a folder mounted from the machine.
ENV MISE_DATA_DIR=/tools/mise \
    RUSTUP_HOME=/tools/rustup \
    CARGO_HOME=/tools/cargo \
    GOPATH=/tools/go \
    GOCACHE=/tools/go/cache

# Read the Rust version from rust-toolchain.toml.
RUN mise settings add idiomatic_version_file_enable_tools rust

WORKDIR /work
