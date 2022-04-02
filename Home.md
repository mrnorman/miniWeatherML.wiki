## miniWeatherML

`miniWeatherML` is a playground for learning and developing Machine Learning (ML) surrogate models. It is realistic enough to be challenging and small enough for rapid prototyping in:
* Data generation and curation
* Machine Learning model training
* ML model deployment and analysis
* End-to-end workflows

### Building an experiment

To build and run an experiment:

* `cd miniWeatherML/build`
* `source machines/[machine_name]/[machine_environment_file].sh`
* `./cmakescript ../experiments/my_experiment_name`
* `make -j [#tasks]`
* `./driver_name ./inputs/desired_input_file.yaml`
* After you're done, if you want to tidy up some, use `./cmakeclean.sh`. It may not get everything, but it'll erase most things.

