`IMRESIGMAHM` is an eccentric, non-precessing spins, inspiral-merger-ringdown (IMR) waveform model. It is composed of two pieces:

* **Inspiral piece (called `InspiralESIGMAHM`):** The inspiral piece comes from a combination of post-Newtonian theory, self-force, and black hole perturbation theory. It is currently implemented in a [private fork](https://git.ligo.org/kaushik.paul/lalsuite/-/tree/enigma_spins_v2023?ref_type=heads) of `LALSuite`.  
* **Plunge-merger-ringdown piece**: Assuming moderate starting eccentricities that will decay by the late inspiral, we use the quasi-circular NR surrogate `NRSur7dq4` for the plunge-merger-ringdown piece for `IMRESIGMAHM`. This requires the `NRSur7dq4`'s [data file](https://git.ligo.org/lscsoft/lalsuite-extra/-/blob/master/data/lalsimulation/NRSur7dq4.h5) to be downloaded. 

  (_Note:_ We also allow other `LALSuite` waveform models to be used as the plunge-merger-ringdown piece; see the optional argument `merger_ringdown_approximant` in the generation functions `get_imr_esigma_waveform` and `get_imr_esigma_modes` [here](https://github.com/gwnrtools/gwnrtools/blob/master/gwnr/waveform/esigma_utils.py). However the default and the most tested choice is `NRSur7dq4`)

* The full IMR waveform `IMRESIGMAHM` is then produced by smoothly attaching the inspiral-piece `InspiralESIGMAHM` to the plunge-merger-ringdown piece `NRSur7dq4`. This attachment is done via the Python package `gwnrtools`. Hence we need to install `gwnrtools` as well.

## Setting up `InspiralESIGMAHM`:

* **Getting the source code:** Clone this [`LALSuite` fork](https://git.ligo.org/kaushik.paul/lalsuite/-/tree/enigma_spins_v2023?ref_type=heads) and switch to the branch `enigma_spins_v2023` which contains the implementation of the inspiral piece of `IMRESIGMAHM`.

  ```
  git clone https://git.ligo.org/kaushik.paul/lalsuite.git
  cd lalsuite
  git checkout enigma_spins_v2023
  ``` 
* **Installing the code:**
  - Activate your `conda` environment. Make sure that the `swig` version in this environment is below `4.2.0` (you can check this by running `conda list swig`). If it isn't, install its version `4.2.0` by running `conda install -c conda-forge swig=4.2.0`. 
  - Now choose/create a directory where you want to install ESIGMA. Let the absolute path of this directory be `/path/to/imresigmahm`.
  - Go back inside the above cloned `LALSuite` fork, and sequentially run the following commands: 
    
    ```
    ./00boot
    ./configure --prefix="/path/to/imresigmahm" --enable-swig-python --disable-laldetchar --disable-lalpulsar --disable-lalapps --enable-mpi=yes --enable-hdf5 CFLAGS="-Wno-error" CXXFLAGS="-Wno-error" CPPFLAGS="-Wno-error" 
    make
    make install
    ```
* **Configuring `conda` to source this `LALSuite` fork automatically on activating the `conda` environment**
  - With your `conda` environment activated, run the following commands:
    ```
    cd $CONDA_PREFIX/etc/conda/activate.d
    ln -s /path/to/imresigmahm/etc/lalsuite-user-env.sh
    ```

## Setting up `NRSur7dq4`:
* Download the `NRSur7dq4` [data file](https://git.ligo.org/lscsoft/lalsuite-extra/-/blob/master/data/lalsimulation/NRSur7dq4.h5) in some directory. Let's say the absolute path to this directory is `/path/to/NRSur7dq4_dir`.
* Append the path of this directory to the shell environment variable `LAL_DATA_PATH` by running: `export LAL_DATA_PATH="$LAL_DATA_PATH:/path/to/NRSur7dq4_dir"`
* To avoid performing the above step in every new terminal session, either add the above command to your `.bashrc` file (or follow the instructions [here](http://gitlab.icts.res.in/akash.maurya/Installation-instructions/wikis/conda-tricks), replacing `PYTHONPATH` with `LAL_DATA_PATH`, to set this environment variable automatically on activating your `conda` environment.)

## Setting up `gwnrtools`:
* Activate your `conda` environment and install `gwnrtools` by running: `pip install git+https://github.com/gwnrtools/gwnrtools.git`

***
If everything went fine, you should be able to generate `IMRESIGMAHM` waveforms now. The instructions to do so and the various functionalities that `IMRESIGMAHM` offers are detailed in [this tutorial notebook](https://github.com/gwnrtools/gwnrtools/blob/master/notebooks/ESIGMA_generation.ipynb). 


