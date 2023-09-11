### Background

Nonlinear stability of systems of PDEs is an unsolved problem. There is no complete, rigorous mathematical theory. There are two concepts, however, that are closely associated with nonlinear stability:

* _positivity preservation_: This is the property that, given a positive initial density and pressure at timestep $n$, the density and pressure are positive at timestep $n+1$. For theoretical background, see [Linde & Roe (1997)](https://deepblue.lib.umich.edu/bitstream/handle/2027.42/77032/AIAA-1997-2098-398.pdf?sequence=1).
* _entropy stability_: This is the property that the *discretized* system of equations obeys the second law of thermodynamics, i.e. the discrete entropy of the simulation must be non-decreasing. There is also a stronger local form, where the entropy variable everywhere obeys an entropy inequality. For theoretical background, see [Harten (1983)](https://www.sciencedirect.com/science/article/pii/0021999183901183).

If a simulation goes unstable, it is almost certainly due to one of the above properties being violated. It is important to note that standard finite volume reconstruction methods do *not* guarantee entropy stability (see [Fjordholm et al. [2012]](https://epubs.siam.org/doi/10.1137/110836961))

### Ways to improve stability

The solution is either to reduce the timestep or add additional dissipation:

* set the initial timestep to be 0.1 or 0.01 of the CFL timestep by setting `sim.initDt_` appropriately

* re-try the hydro update with a smaller timestep (Quokka will do this automatically, but only up to a maximum reduction factor)

* revert to a first-order update in problem cells (this is provably entropy stable, as long as the Riemann solver itself is; Quokka will do this automatically for each RK stage, but currently does not revert to forward Euler in problem cells)

* use wavespeed estimates that are robust for strong shocks (doing this requires additional assumptions about the EOS; Quokka attempts to do this for ideal gases and materials that can be approximated with a Mie-Gruniesen EOS)

* add artificial viscosity (this can be enabled in Quokka with the runtime parameter `hydro.artificial_viscosity_coefficient`; this is identical to the coefficient used in [Colella and Woodward [1984]](https://ui.adsabs.harvard.edu/abs/1984JCoPh..54..174C/abstract))

### Floors: the last refuge of the desperate

As an absolute last resort, one can enable density and/or temperature floors for a simulation using Quokka's `EnforceLimits` function.