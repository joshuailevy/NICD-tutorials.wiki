For this tutorial, we'll be practicing git related commands using the "command line". Although Windows does have a command line, nearly all computing in biology and public health requires access to a UNIX operating system or emulator. Windows users can install a linux subsystem (Ubuntu) by following [these directions](https://learn.microsoft.com/en-us/windows/wsl/install). Once installed, go ahead and open up a "terminal" or "command line" window. 

Before we can start doing analyses, we'll first need to install a series of software packages. The most common way this is done is using conda, a package management system that enables creation of "virtual environments", which can be activated to enable use of desired packages. 

If you have not yet installed or tried out conda or mamba, some details on how to [install](https://docs.anaconda.com/free/anaconda/install/) and [get started](https://conda.io/projects/conda/en/latest/user-guide/getting-started.html). Micromamba (my preferred configuration since it's way faster) install details are available [here](https://mamba.readthedocs.io/en/latest/installation/micromamba-installation.html). 

To create an environment (which here we'll call "test"), you'll enter (if you're using mamba or micromamba, simply swap out conda for the package name in the command, e.g. conda -> micromamba). 

```
conda create -n test
```
This environment can then be activated using the "activate" command:
```
conda activate test
```
If your environment has been activated, you should see "(test)" appear on the left-most part of your command line/terminal. 


Next, you'll want to add some important "channels" that contain key bioinformatics packages to your conda installation:
```
conda config --add channels bioconda
conda config --add channels conda-forge
```

Now we're ready to start installing the packages we want. Here, we should be able to get everything using

```conda install [package name] [another package name]```

Which will install the package of interest and all of the associated dependencies (this may take a few minutes). In practice, you can always just find the conda installation page for you packages to find the specific install command you want [git install page](https://anaconda.org/conda-forge/git). If you ever want to leave your "environment" you can simply type ```conda deactivate```. 

Optional: Sometimes the default "solver" option is a bit slow for conda. You may want to try out the mamba solver instead, which can be installed using 
```
conda install -n base conda-libmamba-solver
conda config --set solver libmamba
```
