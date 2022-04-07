### Using yt to analyze Quokka simulations

It works, but the standard fields such as `('gas', 'density')` are not defined. Instead, you have to use non-standard fields. Run `ds.field_list` to see the fields that exist in the plotfiles. These should be of the form `('boxlib', 'gasDensity')`, etc.

This [WarpX script](https://warpx.readthedocs.io/en/latest/dataanalysis/plot_parallel.html) may be useful as a starting point (you will have to modify the variables/fields that it reads).