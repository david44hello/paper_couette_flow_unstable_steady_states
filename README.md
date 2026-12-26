# Linearly Stable Plane Couette Flow Hides a Nearby Steady Flow with Many Unstable Directions at Every Large Reynolds Number

**Author:** Dave Goel ([ORCID 0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v1` (2026-12-26)  
**Permanent record:** https://mathpreprints.org/RMSBK.DPWTN  
**Preprint (Zenodo, v1):** https://doi.org/10.5281/zenodo.25652471  
**All versions (Zenodo):** https://doi.org/10.5281/zenodo.25652470

## Abstract

Plane Couette flow is linearly stable at every Reynolds number. We prove that for every sufficiently large Reynolds number Re the Navier-Stokes equations in a channel, with periodic boundary conditions of any fixed periods in the horizontal directions and without a body force or an imposed pressure gradient, have a steady solution whose distance from the Couette flow in the maximum norm is between C⁻¹ Re^(-1/2) and C Re^(-1/2), and that the linearization at this solution has at least c Re unstable eigenvalues, counted with multiplicity, whose real parts are bounded below by a positive constant. Consequently the set of the values at time zero of all smooth bounded solutions that exist for all negative times contains a manifold of dimension at least c Re. Up to a small change of the mean shear, the steady solutions consist of copies of a small perturbation of one steady solution in uniform shear without walls, and the number of copies is of the order of Re. This solution without walls is periodic in the horizontal directions, and its part with horizontal mean zero decays exponentially away from a plane. The existence of this solution, a nondegeneracy property in a symmetry class, and one unstable eigenvalue are proved with computer assistance. The passage to all large Reynolds numbers is a perturbation argument that is uniform in the distance of the walls.

## Contents

- `paper/couette_flow_unstable_steady_states_v1.pdf`: the paper (v1, 30 pages).
- `paper/couette_flow_unstable_steady_states_v1.tex`: its LaTeX source.
- `SHA256SUMS`: checksums of the files.

## License

- The paper (`paper/`): Copyright (C) Dave Goel 2026–now. All rights reserved.

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v1`** — [`timestamps/v1/TIMESTAMP_PROOF.md`](timestamps/v1/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v1/SHA256SUMS.txt`](timestamps/v1/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2026-12-26 09:37:00 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #981672** (`2026-12-26 09:56:17 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
