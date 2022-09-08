The community benchmark exists to use miniWeatherML as a 3-D cloud model performance comparison between machines. 

## Workflow
 
```bash
git clone git@github.com:mrnorman/miniWeatherML.git
cd miniWeatherML
git submodule update --init
cd build
source machines/[machine_name]/[environment_file]
./cmakescript ../experiments/community_benchmark
make -j8
[mpirun_command_and_arguments] ./driver ./inputs/input_euler3d.yaml
```

# Requirements
miniWeatherML requires the following packages / libraries aside from the compilers you need for CPU or GPU simulation:
* parallel-netcdf
   - https://parallel-netcdf.github.io
* libyaml-cpp
   - https://github.com/jbeder/yaml-cpp

