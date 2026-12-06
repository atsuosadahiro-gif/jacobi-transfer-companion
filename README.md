# REL-P1 — finite verification companion (v1.0.0)

Companion to Atsuo Sadahiro, *Batch auxiliary information for Jacobi transfer recovery in vacuum plane waves* (2026).

- Preprint: [Hexagon 2612.00553v1](https://hexagonmath.org/2612.00553v1)
- Repository: [jacobi-transfer-companion](https://github.com/atsuosadahiro-gif/jacobi-transfer-companion)
- Author ORCID: [0009-0007-0245-0426](https://orcid.org/0009-0007-0245-0426)
- Expected finite audit: 4,041 checks PASS; certificate and independent audit byte-identical on replay.

The research and this software were prepared with substantial AI assistance under the author’s direction. No external human expert peer review has been completed.

This package contains the exact-rational/directed-dyadic finite computations and independently implemented Taylor-residual checks from a batch-model research stage. It covers 24 finite physical mirror endpoint cases, 60 lower-bound grid designs, finite dense-saturation checks, and two symbolic matrix identities. It does not verify every analytic theorem, compute arbitrary-functional antipodal examples, supply a general reconstruction algorithm, or constitute expert peer review. No sequential-observation work or private ancestry is included.

## Replay

Download and extract [REL-P1-companion-v1.0.0.zip](REL-P1-companion-v1.0.0.zip) from this repository. The archive includes the source, reference outputs, license, and SHA-256 manifest. Requires Python 3 and SymPy. From the extracted directory:

```sh
python -m pip install -r requirements.txt
python replay.py
```

The replay checks the manifest, runs the producer and independent audit in a temporary directory, and compares the two JSON outputs byte-for-byte. The producer and audit mathematical routines are preserved; private parent archive access and lineage checks were removed for this standalone distribution, and the corresponding provenance-only fields/counts were removed from the expected JSON. The original stage is REL-02-R42. The standalone companion is distributed under the MIT License; see LICENSE. The preprint itself is separately licensed CC BY 4.0.

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24909065.svg)](https://doi.org/10.5281/zenodo.24909065)
