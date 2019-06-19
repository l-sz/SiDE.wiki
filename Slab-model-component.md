# Slab density model

With commit 0adbdbbf a slab density distribution model is added to SimpleDiskEnvFit. 

Spatially, the slab is described by `r0`, `r1`, `H0`, `H1` cylindrical coordinates (in cm unit). The slab may have a constant density (`rho0`) and/or constant surface density (`sig0`). If the surface density is given and the height changes with radius, then the density also changes with radial position. Setting `sig0` overwrites `rho0`.

**Important:** the slab model is not a physically motivated density distribution. The model is rectangular or trapezoidal in Cartesian geometry, however, `SimpleDiskEnv` uses spherical coordinates, the grid cells are curved in this geometry. The below figures illustrate the artefacts introduced in spherical coordinates.
The user should ensure that the grid is fine enough to "reasonably" represent the Cartesian trapezoidal geometry.

#### Cases

If `H0` == `H1` and `rho0` or `sig0` is set, then the slab density is constant.

```python
dens = slab(mod.grid, rho0=1e-13, r0=50*nc.au, r1=400*nc.au, H0=50.*nc.au, H1=0.0, smoothed=False)
```

![slab_example_1](uploads/0cbba1f42623dd516a695a8e4e9454a3/slab_example_1.png)

If `H0` != `H1` and `rho0` is set, then the slab density is constant.

```python
dens = slab(mod.grid, rho0=1e-13, r0=50*nc.au, r1=400*nc.au, H0=30.*nc.au, H1=100.0*nc.au, smoothed=False)
```

![slab_example_2](uploads/589d011ed11bcb4dc0b620c8e0da485f/slab_example_2.png)

If `H0` != `H1` and `sig0` is set, then the slab density changes with radial position, while the surface density remains constant.

```python
dens = slab(mod.grid, sig0=500., r0=50*nc.au, r1=400*nc.au, H0=30.*nc.au, H1=100.0*nc.au, smoothed=False)
```

![slab_example_3](uploads/fb9abefa03edecca9aa12b5b9bd4df9c/slab_example_3.png)

```python
dens = slab(mod.grid, sig0=500., r0=50*nc.au, r1=400*nc.au, H0=30.*nc.au, H1=100.0*nc.au, smoothed=True)
```
![slab_example_4](uploads/a47230c502eaa91dc46657e2ee789621/slab_example_4.png)

### Usage in fitting

When used in fitting models to observation data, then the `islab` variable must be set to `True`. Furthermore, at least r0_slab, r1_slab, h1_slab and m_slab (or sig0_slab or rho0_slab) must be set in the parameter file. (See below).

`islab` may be specified when creating the mode by setting, e.g. 
```python
mod  = SimpleDiskEnvFit.radmc3dModel(modpar=par, idisk=False, islab=True).
```
**Important:** `idisk` and `islab` should not be set to `True` at the same time.

### Parameter file keywords

The following keywords and parameters are read from the parameter input file. Note that the keywords used in the parameter file differ from the parameter names of the `slab()` function (e.g. r0_slab vs. r0).

```
 r0_slab : float
         Radial location of slab inner edge. In unit of cm.
 r1_slab : float 
         Radial location of slab outer edge. In unit of cm.
 hr0_slab : float, optional
         Slab height at inner edge. If keyword is not set, then H0 = H1.
         In unit of cm.
 hr1_slab : float, optional
         Slab height at outer edge. If keyword is not set, then H1 = r1.
         In unit of cm.
 sig0_slab : float, optional
         Constant surface density of the slab.  In unit of grams/cm**2.
 rho0_slab : float, optional
         Constant density of the slab. In unit of grams/cm*3. Note that if 
         sig0_slab and rho0_slab are both set, then sig0_slab is used.
 m_slab : float, optional
         If sig0_slab is not set, then sig0 = m_slab / A_d, where A_d is the 
         disk surface area. In unit of grams.
```