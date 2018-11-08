Use these instructions if what you want to do is run Supera on the Tufts cluster.  Furthermore, you want to be able to run a custom version of uboonecode that you can edit.

## A quick note about life inside and outside the container

The filesystem paths are slightly different inside the container (due to a choice by the admins, for which we have no control and must live with -- I'm sure there is a good reason).

Outside the container, on the login node, our network drive is at

    /cluster/tufts/wongjiradlab

Outside the container, but on the worker nodes, the network drive is at

    /cluster/kappa/90-days-archive/wongjiradlab

Inside the container, regardless of on the login or worker nodes, the drive is at

    /cluster/kapp/wongjiradlab

This is something to remember as you set paths for scripts and such.

## Setup the container (for the first time)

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

Here we have to hack a little. We need to make sure we do not setup `larcv 1`, which this version of uboonecode will try to do. Expect this part to change or become obsolete.

* Open `ups/product_deps` with emacs
* Comment out larcv
* Change `cetbuildtools` version to `v7_02_01`
* exit emacs

OK, back to the normal instructions

* `mrbsetenv`. you should see the following

```
Singularity singularity-uboonecode-sl6-v06_26_01_20_e10prof.img:/cluster/kappa/wongjiradlab/twongj01/uboonecode/dev2/srcs/uboonecode/ups> mrbsetenv
The working build directory is /cluster/kappa/wongjiradlab/twongj01/uboonecode/dev2/build_slf6.x86_64
The source code directory is /cluster/kappa/wongjiradlab/twongj01/uboonecode/dev2/srcs
----------- check this block for errors -----------------------
----------------------------------------------------------------
```

You need a copy of `larcv2` now

* go to your `newDev` directory `cd ${MRB_TOP}`
* `git clone https://github.com/nutufts/larcv2`
* `cd larcv2`
* `source configure.sh`

```
Singularity singularity-uboonecode-sl6-v06_26_01_20_e10prof.img:/cluster/kappa/wongjiradlab/twongj01/uboonecode/dev2/larcv2> source configure.sh 
Warning ... missing OpenCV Numpy support. Build without them.

LArCV FYI shell env. may useful for external packages:
    LARCV_INCDIR   = /cluster/kappa/wongjiradlab/twongj01/uboonecode/dev2/larcv2/build/include
    LARCV_LIBDIR   = /cluster/kappa/wongjiradlab/twongj01/uboonecode/dev2/larcv2/build/lib
    LARCV_BUILDDIR = /cluster/kappa/wongjiradlab/twongj01/uboonecode/dev2/larcv2/build

Finish configuration. To build, type:
> make -j4
```

* `git checkout develop`
* `make -j4`

After LArCV2 is built, we now setup `Supera`

* `cd ${MRB_TOP}/srcs/uboonecode/uboone/LArCVImageMaker`
* `chmod +x setup.sh`
* ./setup.sh uboone

Now if you `ls` you should see some soft-link files.

## Setup the container (not the first time)

Login to the Tufts cluster, of course.

Setup the shell to be able to use singularity

    module load singularity

Start-up container

    singularity shell singularity-uboonecode-sl6-v06_26_01_20_e10prof.img
    
You'll see a prompt. Start up a bash shell by typing

    > bash

OK. You're in the container again, running bash.

Go to the directory you made above.

First setup the `ups` products repository.

    source /products/setup

Now setup `mrb`:

     setup mrb

Setup your local working directory

    source localProducts_larsoft_v06_26_01_14_e10_prof/setup

If you did the hack above, which you probably did, you need to setup the specific version of larcv in the container:

    source /usr/local/larcv/configure.sh

Note, however, you can use your own larcv version (if developing side-by-side), just source `configure.sh` from whatever copy of LArCV you want to use.

OK, now you should be able to run

    mrbsetenv

If no errors, you're all set.

## Build your copy of uboonecode

If you went through the trouble above, it's likely that you're trying to make a custom class that prepares some training images. This means modifying or making a new Supera class.  More on that in another tutorial, but assuming you made changes or added a class, you want to build your code.

On Tufts, the login node only allows commands to run for 15 minutes max. If you go over, you get booted from the machine and might get a warning from one of the admins. This means that you'll need to build your code on one of the worker nodes on the grid.

We have a script to help with this.

In the same folder as the container, `/cluster/kappa/wongjiradlab/larbys/images/singularity-uboonecode/`, you'll find the two scripts

* `build_uboonecode.sh`
* `submit_buildjob.sh`

Copy these files somewhere in your working directory. One suggestion is the same folder where `localProducts-blah-blah-blah` is.

The script is short, so we show you what's in it

```
#!/bin/bash                                                                                                                                                                                                 

# This runs inside the container and builds the container                                                                                                                                                   
# We assume you did the first-time setup already                                                                                                                                                            

WORKDIR_INCONTAINER=$1

# setup UPS products                                                                                                                                                                                        
source /products/setup

# seutp MRB                                                                                                                                                                                                 
setup mrb

# go to the working directory                                                                                                                                                                               
cd $WORKDIR_INCONTAINER
source localProducts_larsoft_v06_26_01_14_e10_prof/setup

# setup the working directory                                                                                                                                                                               
mrbsetenv

# setup larcv                                                                                                                                                                                               
cd larcv2
source configure.sh

# go back to the work directory                                                                                                                                                                             
cd $WORKDIR_INCONTAINER

# go into the sources folder                                                                                                                                                                                
cd srcs/uboonecode

# good luck                                                                                                                                                                                                 
mrb i
```

Note that it did much of the commands from the "setting up the code (not for the first time)" section. The only difference is that it calls `mrb i`, which starts the build.  (You can make another copy of this and remove the last line, to have it as a setup script.)

The above script does not need any modifications, but you can see it needs to know where your code lives.

We will run this script on the worker node.

To do this, we use the launch script, `submit_buildjob.sh`. You'll need to edit it. Since it's short, we show it here.

```
#!/bin/bash                                                                                                                                                                                                 

#SBATCH --job-name=ubcode-build-tmw                                                                                                                                                                         
#SBATCH --output=log-ubcode-build-tmw                                                                                                                                                                       
#SBATCH --partition batch                                                                                                                                                                                   
#SBATCH --time=1-00:00:00                                                                                                                                                                                   
#SBATCH --mem-per-cpu=4000                                                                                                                                                                                  

CONTAINER=/cluster/kappa/90-days-archive/wongjiradlab/larbys/images/singularity-uboonecode/singularity-uboonecode-sl6-v06_26_01_20_e10prof.img
WORKDIR=/cluster/tufts/wongjiradlab/twongj01/uboonecode/dev2
WORKDIR_INCONTAINER=/cluster/kappa/wongjiradlab/twongj01/uboonecode/dev2

module load singularity
singularity exec ${CONTAINER} bash -c "cd ${WORKDIR_INCONTAINER} && source build_uboonecode.sh ${WORKDIR_INCONTAINER}"
```
The first part of the script has a bunch of lines starting with `#SBATCH`. These are comments with respect to the bash shell, which is interpreting the commands, but to the job submission program, `sbatch`, it will read these lines to configure the job. So don't delete these.

Things to change:

* change the job name and log file to whatever you want. For example, remove my username.
* change the location of the code directory. you'll notice it's listed twice, that's because of the different paths to the network drive discussed at the top of this page.

To submit the job, simply run

    sbatch submit_buildjob.sh

To check the status of the job

    squeue -u [your username]

You'll see something like

```
[twongj01@login001 LArCVImageMaker]$ squeue -u twongj01
             JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
          34932012     batch     build    twongj01  R 1-19:30:03      1 m3n07
```

Queue codes:

* `R`: running
* `PD`: waiting in line to run

If it's not there, check your log file (the name of which was specified in `submit_buildjob.sh`).

## Running your code

OK, you've got your code built. You're ready to run it.

In the folder with the container, you'll find some example scripts to run your supera job and submit the job to the grid.

Container folder: `/cluster/kappa/90-days-archive/wongjiradlab/larbys/images/singularity-uboonecode`
