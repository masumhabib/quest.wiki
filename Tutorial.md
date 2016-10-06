Tutorials
-------------
-------------

How to setup Netbeans for Remote Debugging
-----------------------------------------------------------------

coming soon...


Setting up working environment for QMICAD
------------------------------------------------------------
Download QMICAD and untar it in `~/usr/src/`
As you have already installed [Boost Lib](https://bitbucket.org/masumhabib/qmicad/wiki/How%20to%20Install%20Boost) and [Armadillo](https://bitbucket.org/masumhabib/qmicad/wiki/How%20to%20Install%20Boost) using our pages, now you have install the build QMICAD.

```
#!bash
cd ~/usr/src/qmicad
./configure
./configure build
```

As per our working tradition, we will always install the stable versions of QMICAD.
```
#!bash
./configure install ~/
```
It will install the QMICAD at `~/usr/local/qmicad-x.yz.n`. 
To change installation directory, change `~/` to `/your/install/path`.

Now if you want to work in different directory. Just make a directory in suitable place.
```
#!bash
cd ~
mkdir TestRun
cd TestRun
```
Now create a shortcut of the installed QMICAD in this directory.
```
#!bash
ln -s ~/usr/local/qmicad-x.yz.n/qmicad .
```

Now you are ready to go. 

Simulating the First Program
----------------------------------------

We have some test programs for you. Its in the directory `~/usr/src/qmicad/test/`.
You have to copy the python script to your directory or you can just use it from there (which will change the ~/usr/src/qmicad/) which we do not prefer.
For copying the python script to your directory (`~/TestRun`) which we have already created...
```
#!bash
cd ~/TestRun
cp  ~/usr/src/qmicad/test/test_dirac_transport.py .
```

Now change according to your need and run the script.
```
#!bash
./test_dirac_transport.py .
```

Your results(structure geometry file `dbg_pot.dat` and result data file `TR_VGGx.yzn_Voa.bcd_VDDe.fgh.dat`) will be saved in `~/TestRun/pn_TE/` or `~/your/directory/pn_TE/`