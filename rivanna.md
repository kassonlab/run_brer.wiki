# rivanna.hpc.virginia.edu

One of the main HPC environments used for development and testing of the [brer](https://github.com/kassonlab/brer_plugin) and [run_brer](https://github.com/kassonlab/run_brer) packages is [rivanna](https://www.rc.virginia.edu/userinfo/rivanna/overview/) at the University of Virginia.

# Recipes for software stacks

## GROMACS 2022

### `modules-rivanna`

I put this file in my home directory and "source

```shell
module load gcc/9.2.0 cuda/11.0.228 openmpi/3.1.6 python/3.8.8
```

### `build-gromacs2022.sh`

Configure and build in a job running on the intended compute node architecture to make the best use of automatic hardware detection features in the GROMACS build system. E.g. `ijob --nodes=1 --ntasks=1 --time=1:00:00 -A kas_dev --partition=gpu --gres=gpu:v100`

The following uses a source distribution for the GROMACS release. If local development will be necessary, clone the repository instead.

```shell
. $HOME/modules-rivanna
module load ninja
export INSTALL=$HOME/install/gromacs2022-mpi-gpu
mkdir gromacs
cd gromacs
wget ftp://ftp.gromacs.org/gromacs/gromacs-2022.tar.gz
tar zxvf gromacs-2022.tar.gz
cd gromacs-2022
mkdir build
cd build
cmake .. -DCMAKE_INSTALL_PREFIX=$INSTALL \
    -DGMX_MPI=ON \
    -DGMX_GPU=CUDA \
    -G Ninja
cmake build . --target install
```