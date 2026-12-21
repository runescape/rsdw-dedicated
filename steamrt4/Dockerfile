# -----------------------------------------------------------------------------
# Copyright (c) 2025 JAGEX LIMITED.  
# All rights reserved.
#
# This Dockerfile and the accompanying source code are licensed under the
# terms specified in the project's LICENSE files. Unauthorized copying,
# modification, distribution, or use of this file is strictly prohibited.
#
# steamcmd is redistributed as part of this project under the terms of
# LICENSE.steamcmd
#
# Description: Container image for RuneScape Dragonwilds dedicated server
# -----------------------------------------------------------------------------

# Global ARGs

ARG PUID=1000
ARG PGID=1000
ARG USER=steam
ARG HOMEDIR="/home/steam"
ARG STEAMCMDDIR="${HOMEDIR}/steamcmd"

#
# Gamelift wrapper build stage
#

FROM golang:1.26-trixie AS gamelift

LABEL maintainer="Spudworks"

# Install build tools if not already present in the image
RUN apt-get update && apt-get install -y --no-install-recommends make ca-certificates unzip \
    && rm -rf /var/lib/apt/lists/*

COPY dependencies/gamelift-wrapper /build

WORKDIR /build

RUN make build

#
# SteamCMD Stage
#

FROM registry.gitlab.steamos.cloud/steamrt/steamrt4/sdk as steamcmd

LABEL maintainer="Spudworks"

WORKDIR /

ARG PUID
ARG PGID
ARG USER
ARG HOMEDIR
ARG STEAMCMDDIR

# Create application user and directories
RUN set -eux; \
    useradd -u "${PUID}" -m "${USER}"; \
    mkdir -p "${STEAMCMDDIR}"; \
    chown -R "${PUID}:${PGID}" "${HOMEDIR}"

# Download and extract SteamCMD
RUN set -eux; \
    curl -fSL \
        https://steamcdn-a.akamaihd.net/client/installer/steamcmd_linux.tar.gz \
        | tar -xzv -C "${STEAMCMDDIR}"

# Initialise SteamCMD
RUN set -eux; \
    chown -R "${PUID}:${PGID}" "${STEAMCMDDIR}"; \
    chmod 0755 "${STEAMCMDDIR}/steamcmd.sh" "${STEAMCMDDIR}/linux32/steamcmd"; \
    cd "${STEAMCMDDIR}"; \
    # valve seem to be blocking github actions IPs so accept 0 or 254 (network error)
    su "${USER}" -c "./steamcmd.sh +quit" || [ $? -eq 254 ]

# RSWD

FROM steamcmd AS RSDW

ARG PUID
ARG PGID
ARG USER
ARG HOMEDIR
ARG STEAMCMDDIR

ENV STEAMAPPID=4019830
ENV STEAMAPP=rsdw
ENV STEAMCMDDIR="${STEAMCMDDIR}"
ENV STEAMAPPDIR="${HOMEDIR}/${STEAMAPP}-dedicated"
ENV STEAMAPPVALIDATE=0

COPY app/entry.sh "/entry.sh"
COPY app/RSDragonwildsGamelift.sh "${HOMEDIR}/gamelift/RSDragonwildsGamelift.sh"
COPY etc/DedicatedServer.ini /etc/default/DedicatedServer.ini
COPY etc/places /etc/default/DedicatedServer.names

COPY --from=gamelift /build/out/linux/amd64/gamelift-servers-managed-containers/amazon-gamelift-servers-game-server-wrapper "${HOMEDIR}/gamelift-wrapper"
COPY etc/gamelift_config.yaml /etc/default/gamelift_config.yaml

ENV DEVBUILD_PRESIGNED_URL=""
ENV GAMELIFT="false"
ENV RSDW_SERVER_NAME="rsdw-container" \
    RSDW_WORLD_NAME="" \
    RSDW_OWNER_ID="" \
    RSDW_PASSWORD="random" \
    RSDW_ADMINS="" \
    RSDW_ADMIN_PASSWORD="random" \
    RSDW_PORT=7777 \
    RSDW_BEACON_PORT=8888 \
    RSDW_ADDITIONAL_ARGS=""

# Set permissions on STEAMAPPDIR
# Permissions may need to be reset if persistent volume mounted
RUN set -x \
        && apt-get update \
        && apt-get install -y --no-install-recommends unzip gettext-base pwgen jq \
        && rm -rf /var/lib/apt/lists/* \
        && mkdir -p "${STEAMAPPDIR}" "${HOMEDIR}/gamelift" \
        && chmod +x "/entry.sh" \
        && chmod +x "${HOMEDIR}/gamelift-wrapper" "${HOMEDIR}/gamelift/RSDragonwildsGamelift.sh" \
        && chown -R "${PUID}:${PGID}" "${STEAMAPPDIR}" "${HOMEDIR}/gamelift" \
        && chmod 0755 "${STEAMAPPDIR}" "${HOMEDIR}/gamelift"

# Switch to user
USER ${PUID}:${PGID}

# Launch entry script
WORKDIR ${HOMEDIR}
ENTRYPOINT exec /entry.sh

# Expose ports
EXPOSE 7777/udp
EXPOSE 8888/udp
