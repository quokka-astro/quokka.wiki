### Using yt to analyze Quokka simulations

_Caution_: There are [known bugs](https://github.com/yt-project/yt/issues/3889) that affect Quokka outputs. [PlotfileTools](https://github.com/BenWibking/quokka/wiki/Analyzing-outputs-with-AMReX-PlotfileTools) can be used instead for axis-aligned slice plots.

It works, but the standard fields such as `('gas', 'density')` are not defined. Instead, you have to use non-standard fields. Run `ds.field_list` to see the fields that exist in the plotfiles. These should be:

```
[('boxlib', 'gasDensity'), ('boxlib', 'gasEnergy'),
('boxlib', 'radEnergy'), ('boxlib', 'scalar'),
('boxlib', 'temperature'), ('boxlib', 'x-GasMomentum'),
('boxlib', 'x-RadFlux'), ('boxlib', 'y-GasMomentum'),
('boxlib', 'y-RadFlux'), ('boxlib', 'z-GasMomentum'), ('boxlib', 'z-RadFlux')]
```

(For details, see the [yt documentation on reading AMReX data](https://yt-project.org/doc/examining/loading_data.html#amrex-boxlib-data).)

One of the most useful things to do is to convert the data into a uniform-resolution NumPy array with the [covering_grid](https://yt-project.org/doc/examining/low_level_inspection.html#examining-grid-data-in-a-fixed-resolution-array) function.

This [WarpX script](https://warpx.readthedocs.io/en/latest/dataanalysis/plot_parallel.html) may be useful as a starting point for visualizing a time series of outputs. This script will require some modification to work with Quokka outputs.
