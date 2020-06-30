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
mrb gitCheckout --repo-type github sbndcode 
```
Can choose to add other Larsoft repositories at this point too (e.g. larreco etc.)
 
#### Build it
```
cd $MRB_BUILDDIR
mrbsetenv
mrb install -j 8     # might be worth building on one of the buildgpvm's to speed this up
mrbslp
```