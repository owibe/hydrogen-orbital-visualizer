# Hydrogen Atomic Orbital Visualizer

Two complementary Python notebooks for computing and visualizing 3D hydrogenic atomic orbitals: an exact analytical implementation from first principles and an *ab initio* quantum chemistry calculation using PySCF.

## Notebooks
1. **`Atom.ipynb` (Analytical):** Constructs a 3D Cartesian-to-spherical grid in atomic units ($a_0$) and evaluates exact probability densities $|\psi_{n,l,m}(r, \theta, \phi)|^2$ using generalized Laguerre polynomials (`scipy.special.genlaguerre`) and spherical harmonics.
2. **`h_orbital.ipynb` (*Ab Initio* / PySCF):** Runs a Restricted Open-Shell Hartree-Fock (`ROHF`) calculation on a hydrogen atom using the `cc-pVTZ` basis set, generates volumetric `.cube` files via `pyscf.tools.cubegen`, and renders positive/negative orbital isosurfaces interactively with `py3Dmol`.

## Quick Start
```bash
pip install -r requirements.txt
jupyter notebook

