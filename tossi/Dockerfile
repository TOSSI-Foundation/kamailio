# SPDX-FileCopyrightText: 2026 TOSSI Foundation
# SPDX-License-Identifier: GPL-2.0-or-later
#
# The TOSSI IMS image: the official Kamailio 6.1.3 image (kamailio-ci) with the ims_auth module of THIS tree (6.1.3 +
# our ims_auth fix), built with CMake like the official image (its version check refuses a module built with make).
# Run from the repository's top folder:
#
#   docker build -f tossi/Dockerfile -t <registry>/kamailio-ims:<version> .
#
# The CSCFs' configs (tossi/config) are not in the image: the TOSSI IMS deploy mounts them, filled in for the server.

# the official image's own Alpine (3.23.4) and compiler, so the module matches its core
FROM alpine:3.23.4@sha256:5b10f432ef3da1b8d4c7eb6c487f2f5a8f096bc91145e68878dd4a5019afde11 AS build
RUN apk add --no-cache build-base cmake bison flex linux-headers libgcrypt-dev libxml2-dev openssl-dev
COPY . /src
WORKDIR /src
RUN cmake -S . -B /build -DCMAKE_INSTALL_PREFIX=/usr -DINCLUDE_MODULES="ims_auth" \
 && cmake --build /build --target ims_auth -j"$(nproc)" \
 && cp /build/src/modules/ims_auth/ims_auth.so /ims_auth.so

FROM ghcr.io/kamailio/kamailio-ci:6.1.3-alpine@sha256:479390ed90ad040fc40d6b02b6ddfcffe07fdfb1a8e008b9c0e7644e141d4810
COPY --from=build /ims_auth.so /usr/lib/kamailio/modules/ims_auth.so
RUN ln -sf /usr/lib/libgcrypt.so.20 /usr/lib/libgcrypt.so && mkdir -p /var/run/kamailio
