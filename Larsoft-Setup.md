## First time setup
```
source /cvmfs/sbnd.opensciencegrid.org/products/sbnd/setup_sbnd.sh
```
 
#### Check sbndcode versions
```
ups list -aK+ sbndcode
```
 
#### Setup with chosen version
```
setup larsoft v08_16_00 -q e17:prof

mrb newDev
source localProducts_larsoft_v08_16_00_e17_prof/setup
cd srcs
mrb g --repo-type github sbndcode 
```
Can choose to add other Larsoft repositories at this point too (e.g. larreco etc.)
Should make sure to clone repositories as shown above and not in the "standard" way (i.e. git clone yada yada) otherwise CMake files become messy and it is a faff to try and fix (will need to run ```mrb uc```)
 
#### Build it
```
cd $MRB_BUILDDIR
mrbsetenv
mrb install -j 4     # might be worth building on one of the buildgpvm's to speed this up
mrbslp
```

## Setup now that it's built (make this a script)
```
source /cvmfs/sbnd.opensciencegrid.org/products/sbnd/setup_sbnd.sh

cd /to/the/install/area
source localProducts_larsoft_v08_16_00_e17_prof/setup
mrbslp
mrbsetenv
```
 
## Wipe install and re-compile from scratch
```
cd $MRB_BUILDDIR
mrb z
mrbsetenv
mrb install -j 4
```

