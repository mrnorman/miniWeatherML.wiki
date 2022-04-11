Again, a "module" has a very loose definition. It accepts the model's coupler state and performs any abritrary work using the model state. It could be File I/O, read-only generation of statistics of the model state, or alteration of the model to represent a physical (or non-physical) process.

* `dynamics_euler_stratified_wenofv.h`
  - This module performs the "dynamics" of the miniWeatherML model, which are arguably the very core of the fluid algorithm.
  - This module integrates the inviscid [Euler](https://en.wikipedia.org/wiki/Euler_equations_(fluid_dynamics)) equations in a stratified, [non-hydrostatic](https://glossary.ametsoc.org/wiki/Nonhydrostatic_model), [fully compressible](https://en.wikipedia.org/wiki/Compressible_flow) context.
  - For simplification, the [co-located ("A-grid")](https://www.cfd-online.com/Wiki/Collocated_grid) Cartesian parallelpiped grid has uniform grid spacing in all dimensions with no terrain.
  - Time-explicit [3rd-order-accurate Strong Stability Preserving Runge-Kutta (SSPRK)](https://en.wikipedia.org/wiki/List_of_Runge%E2%80%93Kutta_methods#Third-order_Strong_Stability_Preserving_Runge-Kutta_(SSPRK3)) time stepping is used.
  - Spatially, high-order-accurate [Finite Volumes](https://en.wikipedia.org/wiki/Finite_volume_method) with [Weighted Essentially Non-Oscillatory (WENO)](https://en.wikipedia.org/wiki/WENO_methods) limiting are used with [flux-form equations](https://en.wikipedia.org/wiki/Euler_equations_(fluid_dynamics)#Conservation_form_3) using a thermodynamic variable of mass-weighted [potential temerature](https://en.wikipedia.org/wiki/Potential_temperature) with an [upwind Riemann solver](https://en.wikipedia.org/wiki/Riemann_solver) for stability.
  - Though the equations are technically inviscid, implicit numerical damping from the upwind Riemann solver (which is sufficient for numerical stability) and the WENO limiting provide numerical diffusion to approximate an Implicit [Large Eddy Simulation](https://en.wikipedia.org/wiki/Large_eddy_simulation) (ILES) notion.
  - The dynamics also transport "tracer masses" such as various forms of water along wind trajectories.
* `microphysics_kessler.h`
  - The microphysics performs phase changes between various forms of water; hydrometeor formation, precipitation fallout, and hydrometeor collisions
  - Kessler microphysics is one of the simplest form of microphysics, supporting only water vapor, cloud liquid, and precipitation liquid (no ice or hydrometeor aggregation).
* `microphysics_p3.h`
  - P3 microphysics is a much larger code with more inclusive physics
  - It is a "two-moment" scheme evolving not only mass but number concentration as well
  - This supports water vapor, cloud liquid, cloud ice, and ice-rime tracers and their second moments (for non-vapor species)
* `column_nudging.h`
  - This computes an initial column, and constantly nudges the model's mean column toward the initial value with a time scale.
  - The main goal is to avoid letting convection dissipate the initial instability and, instead, keeping the atmosphere unstable and amenable to strong convection
* `perturb_temperature.h`
  - This randomly perturbs the lower 1/4th of the atmosphere to generate initial differences that lead into convection
* `sponge_layer.h`
  - This damps the top 10 model layers toward the horizontal mean for each respective layer (except for vertical momentum, which is damped to zero)
  - This is to absorb noisy, insignificant, fast waves like acoustics and gravity waves to keep the overall solution clean of noise.


