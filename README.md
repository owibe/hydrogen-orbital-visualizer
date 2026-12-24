# Hydrogen Atomic Orbital Visualizer

A Python computational chemistry notebook that computes and visualizes 3D hydrogenic atomic orbital probability densities ($|\psi_{n,l,m}(r, \theta, \phi)|^2$) from first principles.

## Methodology
* **3D Spatial Grid:** Constructs a uniform 3D Cartesian grid in atomic units (Bohr radius $a_0$) and converts to spherical coordinates $(r, \theta, \phi)$.
* **Wavefunction Evaluation:** Computes the analytical radial component $R_{nl}(r)$ using generalized Laguerre polynomials (`scipy.special.genlaguerre`) combined with angular spherical harmonics.

## Quick Start
```bash
pip install -r requirements.txt
jupyter notebook Atom.ipynb


Your normal `(chem_env) owibe@...$` prompt will immediately come back, and `README.md` will be saved.


git add README.md
git commit -m "Initial commit: add hydrogen orbital wavefunction notebook and README"
git branch -M main
git remote add origin git@github.com:owibe/hydrogen-orbital-visualizer.git
git push -u origin main

