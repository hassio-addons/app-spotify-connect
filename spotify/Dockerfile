ARG BUILD_FROM=ghcr.io/hassio-addons/base:22.0.1
# hadolint ignore=DL3006
FROM ${BUILD_FROM}

# Set shell
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# Setup base
ARG LIBRESPOT_VERSION="0.8.0"
# hadolint ignore=DL3003
RUN \
    apk add --no-cache \
        libssl3=3.5.10-r0 \
        libcrypto3=3.5.10-r0 \
    \
    && apk add --no-cache --virtual .build-dependencies \
        build-base=0.5-r4 \
        cargo=1.100.1-r0 \
        git=2.56.1-r0 \
        protobuf-dev=31.1-r4 \
        pulseaudio-dev=17.0-r10 \
        cmake=4.3.4-r0 \
        clang20-libclang=20.1.8-r3 \
        openssl-dev=3.5.10-r0 \
    \
    && apk add --no-cache \
        pulseaudio=17.0-r10 \
    \
    && cargo install --force --locked bindgen-cli \
    && export PATH="$HOME/.cargo/bin:$PATH" \
    && cargo install \
        --locked \
        --no-default-features \
        --features "native-tls pulseaudio-backend with-libmdns" \
        --root /usr \
        --bin librespot \
        --version "${LIBRESPOT_VERSION}" \
        --verbose \
        -- librespot \
    \
    && cargo uninstall bindgen-cli \
    && apk del --no-cache --purge .build-dependencies \
    && rm -fr \
        /tmp/* \
        ~/.cargo \
        /usr/.crates.toml \
        /usr/.crates2.json

# Copy root filesystem
COPY rootfs /

# Build arguments
ARG BUILD_ARCH
ARG BUILD_DATE
ARG BUILD_DESCRIPTION
ARG BUILD_NAME
ARG BUILD_REF
ARG BUILD_REPOSITORY
ARG BUILD_VERSION

# Labels
LABEL \
    io.hass.name="${BUILD_NAME}" \
    io.hass.description="${BUILD_DESCRIPTION}" \
    io.hass.arch="${BUILD_ARCH}" \
    io.hass.type="addon" \
    io.hass.version=${BUILD_VERSION} \
    maintainer="Franck Nijhof <frenck@addons.community>" \
    org.opencontainers.image.title="${BUILD_NAME}" \
    org.opencontainers.image.description="${BUILD_DESCRIPTION}" \
    org.opencontainers.image.vendor="Home Assistant Community Apps" \
    org.opencontainers.image.authors="Franck Nijhof <frenck@addons.community>" \
    org.opencontainers.image.licenses="MIT" \
    org.opencontainers.image.url="https://frenck.dev/home-assistant-apps" \
    org.opencontainers.image.source="https://github.com/${BUILD_REPOSITORY}" \
    org.opencontainers.image.documentation="https://github.com/${BUILD_REPOSITORY}/blob/main/README.md" \
    org.opencontainers.image.created=${BUILD_DATE} \
    org.opencontainers.image.revision=${BUILD_REF} \
    org.opencontainers.image.version=${BUILD_VERSION}
