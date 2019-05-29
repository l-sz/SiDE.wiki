# Slab density component

With ... a slab density distribution model is added to SimpleDiskEnvFit. 
Spatially, the slab is described by `r0`, `r1`, `H0`, `H1` cylindrical coordinates (in cm unit). The slab may have a constant density (`rho0`) and/or constant surface density (`sig0`). Setting `sig0` overwrites `rho0`.

If `H0` == `H1` and `rho0` or `sig0` is set, then the slab density is constant.

```python
dens = slab(mod.grid, rho0=1e-13, r0=50*nc.au, r1=400*nc.au, H0=50.*nc.au, H1=0.0)
```

![slab_example_1](uploads/0cbba1f42623dd516a695a8e4e9454a3/slab_example_1.png)

If `H0` != `H1` and `rho0` is set, then the slab density is constant.

```python
dens = slab(mod.grid, rho0=1e-13, r0=50*nc.au, r1=400*nc.au, H0=30.*nc.au, H1=100.0*nc.au)
```

![slab_example_2](uploads/589d011ed11bcb4dc0b620c8e0da485f/slab_example_2.png)

If `H0` != `H1` and `sig0` is set, then the slab density changes with radial position, while the surface density remains constant.

```python
dens = slab(mod.grid, sig0=500., r0=50*nc.au, r1=400*nc.au, H0=30.*nc.au, H1=100.0*nc.au)
```

![slab_example_3](uploads/fb9abefa03edecca9aa12b5b9bd4df9c/slab_example_3.png)