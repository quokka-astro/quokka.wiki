### Background

Nonlinear stability of systems of PDEs is an unsolved problem. There is no complete, rigorous mathematical theory. There are two concepts, however, that are closely associated with nonlinear stability:

* _positivity preservation_: This is the property that, given a positive initial density and pressure at timestep $n$, the density and pressure are positive at timestep $n+1$. For theoretical background, see [Linde & Roe (1997)](https://deepblue.lib.umich.edu/bitstream/handle/2027.42/77032/AIAA-1997-2098-398.pdf?sequence=1).
* _entropy stability_: This is the property that the *discretized* system of equations obeys the second law of thermodynamics, i.e. the discrete entropy of the simulation must be non-decreasing. There is also a stronger local form, where the entropy variable everywhere obeys an entropy inequality. For theoretical background, see [Harten (1983)](https://www.sciencedirect.com/science/article/pii/0021999183901183).

If a simulation goes unstable, it is almost certainly due to one of the above properties being violated. It is important to note that standard finite volume reconstruction methods do *not* guarantee entropy stability.

### Ways to improve stability

The solution is either to reduce the timestep or add additional dissipation:

* re-try the hydro update with a smaller timestep

* revert to a first-order update in problem cells (this is provably entropy stable, as long as the Riemann solver itself is)

* use more robust wavespeed estimates (the Roe-average wavespeeds fail to bound shock speeds in sufficiently strong shocks; doing this requires additional assumptions about the EOS)

* add artificial viscosity (unfortunately, this also adds extra dissipation where it's not really needed)