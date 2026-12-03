<!-- SPDX-FileCopyrightText: 2026 TOSSI Foundation -->
<!-- SPDX-License-Identifier: GPL-2.0-or-later -->

# Kamailio for the TOSSI IMS

This repository is the official Kamailio (https://github.com/kamailio/kamailio), release **6.1.3**, with the TOSSI IMS
changes added as their own commits on top. Everything outside `tossi/` and the one fixed module is Kamailio as released.

| What | Where |
|---|---|
| the `ims_auth` fix | `src/modules/ims_auth/` (`authorize.c`, `ims_auth_mod.c`, `milenage.c`): its own commit |
| the TOSSI IMS configs (P-CSCF, I-CSCF, S-CSCF) | `tossi/config/`; `__PLACEHOLDERS__` are filled in for each server at deploy |
| the TOSSI IMS image | `tossi/Dockerfile`: the official Kamailio 6.1.3 image with this tree's `ims_auth` |

## The `ims_auth` fix

Kamailio 6.1.3's `ims_auth` has four bugs on the local authentication-vector path (av_mode=1, MILENAGE computed by
Kamailio from the SIM's K and OPc):

1. `w_ims_auth_data_set` returns 0 on success, and a route that gets 0 stops: REGISTER is never challenged.
2. the OPc flag is set when OPc is absent, not when it is given: wrong authentication vectors.
3. the AES call passes its arguments in the wrong order: a crash on the first vector.
4. hex parsing stores a byte at the wrong step: K, OPc and AMF are garbled.

Written by Nitin (coRAN Labs) for the TOSSI IMS. The commit's message has the details.

## Build the image

```sh
docker build -f tossi/Dockerfile -t <registry>/kamailio-ims:<version> .
```

TOSSI releases build it with `TOSSI-DEPLOY/tools/release/core-images.sh`, from this repository's `main`.

Kamailio is licensed under the GPL (version 2 or later): `COPYING`. The TOSSI changes are under the same license.
