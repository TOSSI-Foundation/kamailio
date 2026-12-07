<!-- SPDX-FileCopyrightText: 2026 TOSSI Foundation -->
<!-- SPDX-License-Identifier: GPL-2.0-or-later -->

<p align="center">
  <img src="docs/images/tossi_logo.webp" width="96" alt="TOSSI logo">
</p>

<h1 align="center">TOSSI IMS</h1>

<p align="center">
  The SIP server of the TOSSI IMS: P-CSCF, I-CSCF and S-CSCF for voice and messaging over TOSSI Core.
</p>

<p align="center">
  <a href="https://tossi.org/"><b>tossi.org</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/TOSSI-Foundation/TOSSI-CORE">TOSSI Core</a>
  &nbsp;·&nbsp;
  <a href="#build-from-source">Build from source</a>
</p>

## Overview

TOSSI IMS is based on Kamailio, the open source SIP server ([github.com/kamailio/kamailio](https://github.com/kamailio/kamailio)).
This repository is Kamailio release 6.1.3 with the TOSSI changes added as separate commits on top. Everything outside
`tossi/` and the `ims_auth` module is Kamailio as released.

The TOSSI IMS runs three Kamailio instances, one per call session control function (CSCF):

| Function | Role | SIP port | Diameter peer |
|---|---|---|---|
| P-CSCF | First contact point of the UE: registration, IPsec, originating and terminating calls, media through RTPEngine, WebSocket | 5060 (UDP, TCP) | Rx to an Rx/N5 gateway (port 3868) |
| I-CSCF | Entry point of the home network: selects the S-CSCF | 4060 (UDP, TCP) | Cx to an HSS (port 3869) |
| S-CSCF | Registrar and session control: authentication, registration, service triggers | 6060 (UDP, TCP) | Cx to an HSS (port 3869) |

## What TOSSI adds

| Change | Where |
|---|---|
| A fix of the local authentication vector path of `ims_auth` (`av_mode=1`, MILENAGE computed by Kamailio from the SIM's K and OPc) | `src/modules/ims_auth/` (`authorize.c`, `ims_auth_mod.c`, `milenage.c`) |
| P-CSCF, I-CSCF and S-CSCF configurations for the TOSSI IMS | `tossi/config/` |
| S-CSCF authentication against the TOSSI Core UDR: K and OPc are read over the `nudr-dr` REST API and passed to `ims_auth`, so no Cx MAR to an HSS is needed for authentication | `tossi/config/scscf/scscf-sdcore-auth.cfg` |
| The TOSSI IMS container image | `tossi/Dockerfile` |

The `ims_auth` fix corrects four faults in Kamailio 6.1.3 on the `av_mode=1` path:

1. `w_ims_auth_data_set` returned 0 on success, which stops the route, so REGISTER was never challenged.
2. The OPc flag was set when OPc was absent instead of when it was given, which gave wrong authentication vectors.
3. The AES call passed its arguments in the wrong order, which crashed on the first vector.
4. Hex parsing stored a byte at the wrong step, so K, OPc and AMF were garbled.

## Configuration

The files in `tossi/config/` are templates. The TOSSI IMS deployment fills in the placeholders for each server and
mounts the files into the containers; they are not part of the image.

| Placeholder | Value |
|---|---|
| `__IMS_DOMAIN__` | IMS domain, for example `ims.mnc<MNC>.mcc<MCC>.3gppnetwork.org` |
| `__IMS_ADDR__` | Address the CSCFs listen on |
| `__DB_PASS__` | Password of the CSCF MySQL databases |
| `__UDR_URL__` | Base URL of the UDR used by the S-CSCF for authentication |

```text
tossi/config/pcscf/   kamailio.cfg, pcscf.cfg, pcscf.xml (Diameter Rx), dispatcher.list,
                      route/ (register, mo, mt, rtp, websocket, xmlrpc)
tossi/config/icscf/   kamailio.cfg, icscf.cfg, icscf.xml (Diameter Cx)
tossi/config/scscf/   kamailio.cfg, scscf.cfg, scscf.xml (Diameter Cx), dispatcher.list,
                      scscf-sdcore-auth.cfg, CxDataType_Rel7.xsd
```

The configurations are adapted from the Kamailio IMS examples in `misc/examples/ims/`.

## Build from source

### TOSSI IMS image

From the top folder of the repository:

```sh
docker build -f tossi/Dockerfile -t <registry>/kamailio-ims:<version> .
```

The image is the official Kamailio 6.1.3 image (`ghcr.io/kamailio/kamailio-ci:6.1.3-alpine`) with the `ims_auth`
module of this tree. The module is built with CMake on the same Alpine release as the official image, so that it matches
its core. TOSSI releases build the image with the release tools of TOSSI-DEPLOY.

### Kamailio

The full server builds as described in [INSTALL](INSTALL):

```sh
make cfg
make all
make install
```

By default, `make all` does not build modules that need external libraries. Select them with `include_modules`; see
[INSTALL](INSTALL) for the options. The image above uses Kamailio's CMake build (`cmake -S . -B build`) for the
`ims_auth` module.

## Project layout

```text
src/          Kamailio core and modules (src/modules/ims_* for the IMS modules)
tossi/        TOSSI IMS configurations, Dockerfile, README and NOTICE
misc/         Kamailio examples, including the IMS examples in misc/examples/ims/
doc/, etc/    Kamailio documentation and default configuration
pkg/          Kamailio packaging (deb, rpm, Alpine)
cmake/, utils/, test/   Kamailio build files, tools and tests
```

## License

Kamailio is licensed under the GNU General Public License, version 2 or later (see [COPYING](COPYING)). The TOSSI
changes are under the same licence. Copyright remains with the authors shown in each file; [tossi/NOTICE](tossi/NOTICE)
lists the TOSSI changes and the origin of the files in `tossi/`. Anyone who distributes the TOSSI IMS image must make the
corresponding source available under the GPL; this repository serves that purpose.

## References

| Project | Use in this repository | Licence |
|---|---|---|
| [Kamailio](https://github.com/kamailio/kamailio) | Upstream project, release 6.1.3 | GPL-2.0-or-later |
| Kamailio IMS examples (TelcoSuite, `misc/examples/ims/`) | Base of the CSCF configurations in `tossi/config/` | GPL-2.0-or-later |
| `kamailio-ci` image (Kamailio project) | Base of the TOSSI IMS image | |
| [TOSSI Core](https://github.com/TOSSI-Foundation/TOSSI-CORE), [tossi-udr](https://github.com/TOSSI-Foundation/tossi-udr) | 5G core; the S-CSCF reads K and OPc from the UDR | Apache-2.0 |
| IETF RFC 3261 | SIP: Session Initiation Protocol | Specification |
| 3GPP TS 24.229 | IP multimedia call control protocol based on SIP and SDP | Specification |
| 3GPP TS 29.229 | Cx and Dx interfaces based on the Diameter protocol (and `CxDataType_Rel7.xsd`) | Specification |
| 3GPP TS 29.214 | Policy and charging control over the Rx reference point | Specification |
| 3GPP TS 33.203 | Access security for IP-based services (IMS AKA, IPsec) | Specification |
| 3GPP TS 29.504 | Unified Data Repository services (`nudr-dr`) | Specification |
