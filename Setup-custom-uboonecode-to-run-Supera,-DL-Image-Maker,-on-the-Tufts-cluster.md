Use these instructions if what you want to do is run Supera on the Tufts cluster.  Furthermore, you want to be able to run a custom version of uboonecode that you can edit.

The basic outline is

* start singularity: `module load singularity` 
* start a uboonecode singularity container on Tufts
* (inside container) run `source /products/setup` to setup environment variables for the scisoft code
* list the `uboonecode` versions available (spoiler, there is only one): `ups list -aK+ uboonecode`
    
      "uboonecode" "v06_26_01_20" "Linux64bit+2.6-2.12" "e10:prof" ""

