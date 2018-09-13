Use these instructions if what you want to do is run Supera on the Tufts cluster.  Furthermore, you want to be able to run a custom version of uboonecode that you can edit.

The basic outline is

* start singularity: `module load singularity` 
* start a uboonecode singularity container on Tufts
* (inside container) run `source /products/setup` to setup environment variables for the scisoft code
* list the `uboonecode` versions available (spoiler, there is only one): `ups list -aK+ uboonecode`
    
      "uboonecode" "v06_26_01_20" "Linux64bit+2.6-2.12" "e10:prof" ""

* `setup mrb`
* `setup uboonecode v06_26_01_20 -q e10:prof`
* `export MRB_PROJECT=larsoft`
* go to `/cluster/kappa/wongjiradlab/[your user name]`, make a directory for this new code, e.g. `mkdir dev`
* `cd dev`
* `mrb newDev`
* `source localProducts_larsoft_v06_26_01_14_e10_prof/setup`
* `cd srcs`
* `mrb g uboonecode`
* `cd uboonecode`
* `git checkout -b DL_br_larcv2 origin/DL_br_larcv2`

Here we have to hack a little. We need to make sure we do not setup `larcv 1`, which this version of uboonecode will try to do.