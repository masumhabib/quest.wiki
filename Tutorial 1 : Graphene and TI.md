Here we will explain how to run a simple script using QMICAD library for Graphene or TI.

Running Example Scripts
------------
* After building the code, one can find the necessary output files in `./obj/qmicad-x.yy.z/` directory.
* Sample scripts are automatically copied to `./obj/qmicad-x.yy.z/test/`directory.
* `$ cd ./obj/qmicad-x.yy.z/tests/`
* Make sure you already have the static link to qmicad library folder `./obj/qmicad-x.yy.z/qmicad` in your `./obj/qmicad-x.yy.z/tests` directory. Otherwise, make one, `$ ln -s ../qmicad/ qmicad`
* Then run any sample script provided, for example - `./test_dirac_transport.py`

Example Scripts
------------
* `test_dirac_band.py` -> Band structure for Graphene or TI
* `test_dirac_transport.py` -> Transmission calculation for Graphene or TI