<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN IEC Core — README
-->

<div align="center">
  <img src="docs/assets/repo_header.png"
       alt="Particle trajectories cross a translucent electrostatic potential well.">
</div>

# SCPN IEC Core

[![CI](https://github.com/anulum/scpn-iec-core/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-iec-core/actions/workflows/ci.yml)
[![CodeQL](https://github.com/anulum/scpn-iec-core/actions/workflows/codeql.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-iec-core/actions/workflows/codeql.yml)
[![Pre-commit](https://github.com/anulum/scpn-iec-core/actions/workflows/pre-commit.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-iec-core/actions/workflows/pre-commit.yml)
[![Security audit](https://github.com/anulum/scpn-iec-core/actions/workflows/security-audit.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-iec-core/actions/workflows/security-audit.yml)
[![Docs](https://github.com/anulum/scpn-iec-core/actions/workflows/docs.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-iec-core/actions/workflows/docs.yml)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/anulum/scpn-iec-core/badge)](https://scorecard.dev/viewer/?uri=github.com/anulum/scpn-iec-core)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24910248.svg)](https://doi.org/10.5281/zenodo.24910248)
[![License: AGPL-3.0-or-later](https://img.shields.io/badge/License-AGPL--3.0--or--later-blue.svg)](LICENSE)
[![Commercial license available](https://img.shields.io/badge/Commercial_license-available-success.svg)](mailto:protoscience@anulum.li?subject=SCPN%20IEC%20Core%20Commercial%20License)
[![Sponsor](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/anulum)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-anulum-ffdd00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/anulum)

Governed device-family repository for inertial electrostatic confinement
(IEC) fusion systems within the SCPN Reactor Systems Research Group. This
repository is the designated owner of device-level truth for the two IEC
configurations of the SCPN Phase Orchestrator reactor registry:
`gridded_iec` (gridded electrostatic potential well) and `polywell`
(electrostatically biased magnetic cusp).

**Evidence maturity: `computational_prototype`** (per-capability; ADR 0002).
Three capabilities are implemented: the device configuration model —
validated parameter objects with documented consistency estimates,
canonical serialisation, and a data-only SPO registry pin
(evidence: `VALIDATION.md#device-configuration-model`); the
diagnostic and clock semantics model — synthetic channel and clock
declarations aligned fail-closed with the pinned SPO observability
catalogue (ADR 0003, evidence:
`VALIDATION.md#diagnostic-and-clock-semantics`); and level-0 device
physics — the published closed-form geometry of a spherical cathode
grid, its aperture count, transparency metrics and the geometric bound
those place on ion recirculation, evaluated on a declared grid and
anchored on values filed sources print (ADR 0005, evidence:
`VALIDATION.md#level-0-device-physics`). No parameter set or
channel describes any real machine or diagnostic; the claim inventory
is empty and verified by the domain validator.

## Scope

This repository owns, for the IEC device family:

- the device boundary: plant and experiment truth, lifecycle, and
  configuration policy for devices whose reaction workflow is an
  electrostatic potential well accelerating and recirculating ions towards
  a dense core — the gridded fusor (transparent cathode grid) and the
  Polywell (virtual cathode formed by electron injection into a
  magnetic-cusp trap, removing grid interception losses);
- potential-well and recirculation semantics as device truth: well-depth
  declarations, grid-transparency or electron-confinement budgets,
  core-convergence declarations, and continuous-discharge operation
  facets;
- diagnostic semantics, reference frames, and clock identity declarations;
- actuator-response model boundaries and the declared safety envelope;
- the device-owned CONTROL adapter specification;
- the binding to the SCPN Phase Orchestrator reactor registry
  (version `1.0.0`, digest
  `786d9542ce76c56dd7748fa948b17efed6c073525e527ce90e6d5e29a2d00090`);
- the machine-readable domain manifest `reactor-domain.json` and the derived
  Studio portfolio descriptor (integration state `not_federated`).

### Registry-family note

The registry classifies `gridded_iec` as `electrostatic` and `polywell` as
`magnetic_open` (for its cusp topology). The portfolio standard
intentionally assigns both to this repository because the device-level
energy and reaction workflow of each is the electrostatic potential well;
this manifest therefore declares device-family truth `electrostatic`, and
the machine-readable map records the distinction. Purely magnetic cusp
confinement belongs to `SCPN-MAGNETIC-CUSP-CORE`.

## Explicit exclusions

- **Purely magnetic cusp confinement**: `SCPN-MAGNETIC-CUSP-CORE`.
- **Magnetic mirrors**: `SCPN-MIRROR-CORE`.
- **Beam-target fusion** (externally accelerated beams on targets; the
  IEC's recirculating-ion reactions are device truth here):
  `SCPN-BEAM-TARGET-CORE`.
- **Solver mathematics and validation evidence**: `SCPN-FUSION-CORE` until
  an exact surface passes the reactor family migration gate; no solver code
  exists in, or was copied into, this repository.
- **Typed signal semantics and comparability**: `SCPN-PHASE-ORCHESTRATOR`
  (review-only output; never actuation).
- **Control admission and action formation**: `SCPN-CONTROL` is the sole
  software authority that forms an admitted `ControlAction`.
- **Machine protection**: independent systems retain the final veto.
- **Portfolio presentation, identity, entitlement, and execution gating**:
  `SCPN-STUDIO`.

## Non-claims

This repository is not machine-ready, not safety-certified, and not
reactor-ready. It contains no implemented solver, no controller, no
benchmark result, no experimental correlation, no dataset, and no published
artefact, and no parameter set describes or validates any real machine. Grid-geometry, electron-injection, and fuel choices
(including aneutronic ambitions) are configuration facets, not separate
claims. No capability has reached any
evidence-maturity state beyond `computational_prototype`.

## Installation

The package needs Python 3.13 or later and has no runtime dependencies. It is
installed from this repository; it is not on PyPI yet.

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install "scpn-iec-core @ git+https://github.com/anulum/scpn-iec-core.git@v0.1.0"
```

For an environment whose every download is checked against a hash, install
from a checkout of the release tag. The build back-end comes from its own
hash-locked set first, and the package is then built without build
isolation, so pip fetches nothing unhashed:

```bash
git clone --branch v0.1.0 https://github.com/anulum/scpn-iec-core.git
cd scpn-iec-core
python -m pip install --require-hashes -r requirements-build.txt
python -m pip install --no-build-isolation --no-deps .
```

## Quick start

Validate a synthetic gridded configuration and evaluate the level-0
estimate of how many passes an ion may make through a cathode grid of the
configured 95 % transparency. The parameter set describes no real machine;
the registry pin is the one this repository binds to.

```python
from scpn_iec_core import configuration_from_record
from scpn_iec_core.physics import maximum_ion_passes

record = {
    "identifier": "gridded_iec",
    "confinement": {
        "kind": "gridded",
        "cathode_grid_transparency": 0.95,
        "polyhedral_coil_count": 0,
    },
    "drive": {"well_voltage_kv": 80.0},
    "registry": {
        "version": "1.0.0",
        "digest_sha256": "786d9542ce76c56dd7748fa948b17efed6c073525e527ce90e6d5e29a2d00090",
    },
}
configuration = configuration_from_record(record)
print(configuration.digest_sha256())
print(f"{maximum_ion_passes(0.95):.0f} passes through a 95 % transparent grid")
```

It prints the configuration digest and the pass estimate:

```text
c3b2a88a7114b0b25dbdac3cf0ce3280aa16a910d65f13f36f9fa277d95ffe32
10 passes through a 95 % transparent grid
```

`tests/test_readme_quick_start.py` runs this example and compares its output
with the text above.

## Architecture

The five-surface boundary and the position of this repository in the SCPN
ecosystem are defined in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) and
fixed by
[`docs/adr/0001-repository-boundary.md`](docs/adr/0001-repository-boundary.md).
The threat model is in [`docs/THREAT_MODEL.md`](docs/THREAT_MODEL.md); the
CONTROL adapter contract is in
[`docs/CONTROL_ADAPTER_SPECIFICATION.md`](docs/CONTROL_ADAPTER_SPECIFICATION.md).

## Validation

Every gate currently active in this repository is listed in
[`VALIDATION.md`](VALIDATION.md). The local sequence is:

```bash
make lint        # ruff check, ruff format --check, pydoclint
make typecheck   # mypy --strict and basedpyright
make test        # pytest with 100 % statement and branch coverage on src/ and tools/
make validate    # domain manifest, descriptor, inventory, and workflow checks
make links       # strict documentation site and its internal links
make changelog   # change fragments render
make preflight   # the full fail-closed gate sequence
```

## Security

See [`SECURITY.md`](SECURITY.md) for the supported states and the private
reporting route (<protoscience@anulum.li>).

## Licensing

AGPL-3.0-or-later for the public repository, with a commercial licence
available (see [`NOTICE.md`](NOTICE.md)). Licence texts are under
[`LICENSES/`](LICENSES/); machine-readable licensing metadata follows
REUSE 3.x (`REUSE.toml`).

## Citation

Citation metadata is provided in [`CITATION.cff`](CITATION.cff). Every release
is archived on Zenodo under the concept DOI
[10.5281/zenodo.24910248](https://doi.org/10.5281/zenodo.24910248), which always
resolves to the latest version. The source archive of version 0.1.0 has the
version DOI [10.5281/zenodo.24910249](https://doi.org/10.5281/zenodo.24910249).

<p align="center">
  <a href="https://www.anulum.li">
    <img src="docs/assets/protoscience_logo.png" height="44" alt="PROTOSCIENCE">
  </a>
  <br><br>
  <a href="https://www.anulum.li">
    <img src="docs/assets/anulum_logo.png" height="70" alt="ANULUM">
  </a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.anulum.li">
    <img src="docs/assets/fortis_studio_logo.jpg" height="70" alt="Fortis Studio">
  </a>
  <br>
  <em>Developed by <a href="https://www.anulum.li">ANULUM</a> / Fortis Studio under PROTOSCIENCE</em>
</p>

## Text and data mining reservation

The rightsholder, Miroslav Šotek (ANULUM), expressly reserves the use of the
works in this repository for text and data mining, including the collection of
this content for, and its use in, training, fine-tuning or evaluating machine
learning and artificial intelligence models, in accordance with Article 4(3) of
Directive (EU) 2019/790 and the national provisions transposing it.

No permission for such use has been granted beyond what the licence in
`LICENSE` grants. This reservation does not change that licence: uses the
licence permits remain permitted on its terms, including its attribution and
share-alike conditions.

Reservation made on 2026-10-19. Requests for permission: contact the
rightsholder through the contact listed in this repository.
