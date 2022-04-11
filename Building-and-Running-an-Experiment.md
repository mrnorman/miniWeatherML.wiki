To build and run an experiment:

* `cd miniWeatherML/build`
* `source machines/[machine_name]/[machine_environment_file].sh`
* `./cmakescript ../experiments/my_experiment_name`
* `make -j [#tasks]`
* `mpirun -n [#tasks] ./driver_name ./inputs/desired_input_file.yaml`
* After you're done, if you want to tidy up some, use `./cmakeclean.sh`. It may not get everything, but it'll erase most things.
