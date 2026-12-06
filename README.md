# omega-navier-stokes

**3D Navier–Stokes — Dyadic BKM, Biot–Savart & High-Shell Blowup Certificates**

## What This Unlocks
Standalone Pure Seeded Omega (OM-2) + Lean 4 verification suite attacking 3D Navier–Stokes regularity via dyadic Beale–Kato–Majda (BKM) shells, Biot–Savart vorticity bounds, and high-shell blowup certificates.

> **Honest Scope:** All open conjectures remain explicitly open unless unconditionally proved. Every claim in this repository is scoped strictly to the formally verified Lean 4 theorems, pure seeded `OM-2` witnesses, and hardware/audit receipts archived here.

This repository is a dedicated standalone mirror of the **3D Navier–Stokes — Dyadic BKM, Biot–Savart & High-Shell Blowup Certificates** track from [`omega-principia`](https://interplane.io/drakestapleton/omega-principia), preserving canonical Owl Library of Liberty numbering while making every paper, Lean proof, pure-`.om` source, and receipt directly browsable.

## Track Summary
- **3-Node `OMSC01` Capsules (`.omp`):** 3
- **Live Zenodo Publications:** 3
- **Lean 4 Proof Files (`.lean`):** 3
- **Pure Seeded `OM-2` Source Files (`.om`):** 7
- **Tracked Archive Files:** 38

## Archived Papers & Live Zenodo DOIs
| Paper Stem | Capsule (`.omp`) | Live Zenodo DOI |
| :--- | :--- | :--- |
| `navier_stokes_biot_savart_collider` | `paper/navier_stokes_biot_savart_collider.omp` | [10.5281/zenodo.24729812](https://zenodo.org/records/24729812) |
doi=10.5281/zenodo.24729812
url=https://zenodo.org/records/24729812
| `navier_stokes_dyadic_bkm_collider` | `paper/navier_stokes_dyadic_bkm_collider.omp` | [10.5281/zenodo.24736823](https://zenodo.org/records/24736823) |
doi=10.5281/zenodo.24736823
url=https://zenodo.org/records/24736823
| `navier_stokes_high_shell_blowup_cert` | `paper/navier_stokes_high_shell_blowup_cert.omp` | [10.5281/zenodo.24738072](https://zenodo.org/records/24738072) |

## Reproducing & Verifying Locally
```sh
shasum -a 256 -c docs/evidence/SHA256SUMS.txt
for f in paper/*.omp; do omega-inspector verify-capsule "$f" --json; done
```

## License & Author
- **Author:** M. Drake Stapleton (ORCID [0009-0002-6890-7111](https://orcid.org/0009-0002-6890-7111))
- **License:** `Apache-2.0 WITH LLVM-exception` (see [LICENSE](LICENSE) and [NOTICE](NOTICE)).
