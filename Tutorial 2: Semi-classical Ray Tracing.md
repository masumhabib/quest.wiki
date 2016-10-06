Here we will explain how to run a simple script using `tmfsc` library for Semi-classical ray tracing simulation.

Running Example Scripts
------------
* After building the code, one can find the necessary output files in `./Debug/quest-x.yy.z/` directory.
* Sample scripts are automatically copied to `./Debug/quest-x.yy.z/test/`directory.
* `$ cd ./Debug/quest-x.yy.z/tests/`
* One has to copy some necessary files before running this simulation. `$ ln -s ../simulators/tmfsc/* .` is the better option as you will not have to do this anymore other than first time as you build the library with some change at later point. But sometimes it does not work and you might have to `$ cp ../simulators/tmfsc/* .` each time you change the library.
* Then run any sample script provided, for example - `$ python hallbar.py tmfsc_simu.py`

Example Scripts
------------
* `tmfsc_simu.py`


Common Errors in Rivanna
------------
* In `./CMakeLists.txt` file change the line(28) `set(CMAKE_CXX_FLAGS_RELEASE " -m64 -O3 -DNDEBUG")` to `set(CMAKE_CXX_FLAGS_RELEASE " -m64 -O3 -DNDEBUG -lpython2.7")`
* In `./contrib/tmfsc/lib/include/simulator.h` comment out line(37) `//using maths::armadillo::fill;`. Use `maths::armadillo::fill::zeros` instead of `fill::zeros` whereever it is used in that file.
