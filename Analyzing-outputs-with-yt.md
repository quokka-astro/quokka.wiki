### Using yt to analyze Quokka simulations

It works, but the standard fields such as `('gas', 'density')` are not defined. Instead, you have to use non-standard fields. Run `ds.field_list` to see the fields that exist in the plotfiles. These should be:

```
[('boxlib', 'gasDensity'), ('boxlib', 'gasEnergy'),
('boxlib', 'radEnergy'), ('boxlib', 'scalar'),
('boxlib', 'temperature'), ('boxlib', 'x-GasMomentum'),
('boxlib', 'x-RadFlux'), ('boxlib', 'y-GasMomentum'),
('boxlib', 'y-RadFlux'), ('boxlib', 'z-GasMomentum'), ('boxlib', 'z-RadFlux')]
```

This [WarpX script](https://warpx.readthedocs.io/en/latest/dataanalysis/plot_parallel.html) may be useful as a starting point (you will have to modify the variables/fields that it reads).