## miniWeatherML

`miniWeatherML` is a playground for learning and developing Machine Learning (ML) surrogate models. It is realistic enough to be challenging and small enough for rapid prototyping in:
* Data generation and curation
* Machine Learning model training
* ML model deployment and analysis
* End-to-end workflows

### Code description

The code is written in portable C++ using the Yet Another Kernel Library (YAKL, https://github.com/mrnorman/YAKL). The main code uses a `real` type for all floating point values, which is `typedef`'d to `double`. Also, `miniWeatherML/model/main_header.h` defines a set of YAKL `Array` `typedef`'s for conveniently defining multi dimensional arrays of various types and dimensionalities that are either `const` (i.e. read-only) or non-`const` (i.e. read or write) or in host or GPU device memory.

By default, all arrays are in device memory. All YAKL `Array` objects are contiguous under the hood and, by default, use C-style indexing, meaning row-major ordering with the last index varying the fastest in memory and zero-based indexing. Essentially, if you were to create a naive C multi-dimensional array, `real myarr[dim1][dim2][dim3];`, you would do this in YAKL with `real3d myarr("myarr",dim1,dim2,dim3);`. Also, the naive C-style indexing `myarr[0][1][2]`, would become in YAKL: `myarr(0,1,2)`. For Kokkos users, this is very similar to a Kokkos `View` with the `LayoutRight` template parameter.

To express parallelism for, say, three tightly nested loops, the `parallel_for` function is used as follows (again with great similarities to Kokkos):

```C++
// for (int k=0; k < nz; k++) {
//   for (int j=0; j < ny; j++) {
//     for (int i=0; i < nx; i++) {
//       loop body...
//     }
//   }
// }
// The above loop, when parallelized, will become:
yakl::c::parallel_for( yakl::c::Bounds<3>(nz,ny,nx) ,
                       YAKL_LAMBDA (int k, int j, int i) {
  // loop body...
});
```

In the `Bounds` the left-most is always the slowest varying loop, and the right-most is always the fastest varying. For more information about using YAKL, please see the above github link.



### Directory Structure

* `build`
  - The code is built from the `build` directory, which contains a couple of build and cleaning scripts as well as a `machines` directory, which contains environment files sourced before building (to determine, e.g., whether to run the code on the CPU or GPU or what flags to use).
* `experiments`
  - Users and developers are encouraged to place their experiments as a subdirectory in the `experiments` directory. Each subdirectory will contain a set of driver `.cpp` source files, and a `CMakeLists.txt`, which defines how to build them
  - `experiments/my_experiment/custom_modules`
    * Custom modules for use in the driver at initialization, during time stepping, or at finalization will be placed in here.
    * As will be seen later, the main `modules` directory are intended to have identical APIs for easy use and integration by experiments. These modules, while encouraged to maintain a similar API, can have whatever interface they want because they are only called by the experiment drivers for this specific experiment directory.
  - `experiments/my_experiment/inputs`
    * Input files for these experiments will be placed in here.
* `external`
  - All external packages needed by miniWeatherML (currently only YAKL, https://github.com/mrnorman/YAKL) go here
* `model`
  - This contains a `CMakeLists.txt` file that encapsulates all of the common model infrastructure and modules into the `model` library. Thus, when creating a new experiment, the experiment folder's `CMakeLists.txt` only needs to `add_subdirectory(../../model model)` and link to that library to get everything in the miniWeatherML common model infrastructure.
  - `model/core`
    * This holds the core infrastructure of miniWeatherML, which is mostly encapsulated in the `core::Coupler` class, which holds all of the model's data and options at any given time, and the `core::MultiField` class, which allows the user / developer to aggregate multiple arrays of the same type and rank into a single aggregated array.
  - `model/dynamics`
    * This holds the solver for the moist Euler equations for stratified non-hydrostatic flow. This class, `Dycore.h`, integrates the Euler equations and transport tracer species used by the physics packages
    * As far as miniWeatherML is concerned, the `Dycore` class is just a class that has an initialization module function, a time stepping module function, and a finalization module function (more on this later).
  - `model/physics`
    * This holds the physics packages such as microphysics, sub-grid-scale dynamics, and others. These and the `Dycore` are all treated as miniWeatherML modules.
  - `model/modules`
    * This holds miscellaneous classes and functions that alter the coupler's state in various ways to enforce different behavior and physics.
    * These should only include modules likely to be used by multiple experiments. Experiment-specific modules should go in the `custom_modules` subdirectory of the experiment directory.
    * There are only three types of modules that should be defined in this folder:
      - "Initialization modules" that take only the coupler state as a parameter: e.g., `my_module_init( core::Coupler &coupler ) { ... }` and are only called at model initialization
      - "Time stepping modules" that take two parameters, the coupler state and the model time step: e.g., `my_module_time_stepper( core::Copuler &coupler , real dtphys ) { ... }` and are called each model time step
      - "Finalization modules" that take only the coupler state as a parameter: e.g., `my_module_finalize( core::Coupler &coupler ) { ... }` and are called only after the time stepping is complete.
    * Modules and custom modules may be simple functions or classes with complex persistent internal states. So long as classes expose functions of the form of initialization, time stepping, or finalization modules, they can have pretty much any internal working.

### Setting up experiments

Users / developers are encouraged to place their experiments in the `experiments` directory. The `experiments/supercell_example` is there as an example of how to set this up with an example driver, `CMakeLists.txt` file, and `inputs` input file directory using YAML formatting for input files. You will almost certainly also need to add a `custom_modules` directory with modules that do custom things for your experiment like generate statistics about the data you want to emulate with a ML model, generate / curate data for your ML model, and deploy a trained ML model.

### Building an experiment

To build and run an experiment:

* `cd miniWeatherML/build`
* `source machines/[machine_name]/[machine_environment_file].sh`
* `./cmakescript ../experiments/my_experiment_name`
* make -j [#tasks]
* `./driver_name ./inputs/desired_input_file.yaml`

