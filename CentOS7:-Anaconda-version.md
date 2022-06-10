These instructions are for CentOS7 on a high-performance computer cluster, such as the HPC at the UMC Utrecht. Any given HPC is usually managed and users do not normally have administrator rights. Therefore it is advised to install a distribution of `(ana)conda`. Another advantage is that using a virtual environment within an `(ana)conda`-installment would preserve versions of installed packages.

### Step 1: check what is available on the system
Let's first check whether some packages are installed already.

```
for PACK in curl cvs gcc gcc-c++ gimp git libtool openjpeg perl svn vim wget giflib-devel libjpeg-devel libtiff-devel libpng-devel freetype-devel; do echo "* checking [ "$PACK" ]...."; command -v "$PACK"; echo "---------"; echo ""; done
```

### Step 2: get `conda`
We require `conda` to have full control on the installation of required libraries and packages for `slideToolKit`, it will work with `python 3.7+`. If you want to also use this environment for deeplearning with `TensorFlow` make sure you install the `python 3.7` version of `anaconda`, `TensorFlow` is not yet optimized for newer `python` versions.


#### Step 2A: update anaconda

Perhaps `conda` is already installed. Just make sure it is up-to-date.

```
conda update -n base conda
```

#### Step 2B: installation `(ana)conda`

Make sure to download the right package from the offical `miniconda`, this should be for `python 3.7`: 

* [Miniconda3 X86](https://repo.anaconda.com/miniconda/Miniconda3-latest-MacOSX-x86.sh)

```
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-MacOSX-x86.sh
```

You could also install `anaconda` but be aware this is a quite bloated version with a lot of things you do not necessarily need: 

- [python 3.7](https://repo.anaconda.com/archive/Anaconda3-2020.11-Linux-x86_64.sh), this should be `Anaconda3-2020.11-MacOSX-x86_64`.
- [python 3.8](https://repo.anaconda.com/archive/Anaconda3-2021.05-MacOSX-x86_64.sh), this should be `Anaconda3-2021.05-MacOSX-x86_64`.


```
wget https://repo.anaconda.com/archive/Anaconda3-2021.05-MacOSX-x86_64.sh
```


Next execute the following code.

```
bash Miniconda3-latest-MacOSX-x86.sh
```

Or if you chose Anaconda3:

```
bash Anaconda3-2021.05-MacOSX-x86_64.sh
```

And follow the instructions. 


#### Step 2C: wrap-up installation

If you don't want `conda` to be loaded on startup, you can execute the following command.

```
conda config --set auto_activate_base false
```

And don't forget to cleanup afterwards.

```
rm -v Anaconda3-2021.05-Linux-x86_64.sh
```

### Step 3: make a module for anaconda

You can create a [`modulefile`](https://lmod.readthedocs.io/en/latest/015_writing_modules.html) to make loading this particular `anaconda` installment easy and fun.

Create a text file with the following contents.

```
help(
[[ anaconda(version 3-8.202105) Anaconda, containing CellProfiler 4.1.3
]])

whatis("anaconda(version 3-8.202105) Anaconda, containing CellProfiler 4.1.3")

local version = "3-8.202105"

local base = "/hpc/local/$MY_DISTRO/$MY_GROUP/software/Anaconda3_2021_05"

conflict("anaconda")

prepend_path("PATH", pathJoin(base, "bin"))

```

Your administrator can tell you precisely where these `modulefiles` should be stored. In our case, they are in a folder `/hpc/local/CentOS7/dhl_ec/etc/modulefiles/anaconda` for our group. Save the text-file as `3-8.2021.05.lua` in the `modulesfiles`-directory.

Restart your shell:

```
source $HOME/.bashrc
source $HOME/.bash_profile
```

You can now load your fresh `anaconda` installation:

```
module load anaconda/3-8.202105
```

### Step 4: installation slideToolkit
Download and install the latest version of the [`slideToolKit`](https://github.com/swvanderlaan/slideToolKit) from `GitHub`. First create and go to the git directory, then download the slideToolkit.

`/hpc/local/CentOS7/dhl_ec`: this is the folder where you are supposed to install software on your system.

```
mkdir -p /hpc/local/CentOS7/dhl_ec/ && cd /hpc/local/CentOS7/dhl_ec
```
```
if [ -d /hpc/local/CentOS7/dhl_ec/slideToolKit/.git ]; then \
		cd /hpc/local/CentOS7/dhl_ec/slideToolKit && git pull; \
	else \
		cd /hpc/local/CentOS7/dhl_ec/ && git clone https://github.com/swvanderlaan/slideToolKit.git; \
	fi
```

Add symbolic links in `~/bin/`. Now the slideToolkit will be availabe in your PATH. Adding the slideToolkit tools to your PATH makes it easier to acces the slideToolkit commands.

```
mkdir -p ~/bin/ && ln -s -f -v /hpc/local/CentOS7/dhl_ec/slideToolKit/slide* ~/bin/
```

### Step 5: install a virtual environment

Next you should create a _virtual environment_ within which we will install the required packages for **slideToolKit** and **CellProfiler**. We created a [`yml`](https://carpentries-incubator.github.io/introduction-to-conda-for-data-scientists/04-sharing-environments/index.html) which will setup a virtual environment and installs the required packages through `conda` and `pip3`. 
You can find the `yml` here: `[PATHTO]/slideToolKit/conda_yml/conda3_8_cp413.v1.yml`.

Next enter the following.

```
conda env create -f conda3_8_cp413.v1.yml
```

#### Controlling the virtual environment

##### Activating

Activating (or switching between) your virtual environment(s) is easy. 

```
conda activate cp4
```

This modifies the `PATH` and `shell` variables to point your macOS to the specific `python` set-up you (just) installed. You'll note that the command prompt now indicates which `Conda` environment you are currently in by prepending `(cp4)`.

##### Listing available environments

You can also list the available environments. I tend to forget what I installed, so it comes in handy for me :see_no_evil:.

```
conda env list
```

This results in the following for example:

```
# conda environments:
#
base                  *  /Users/username/miniconda3
cp4                      /Users/username/miniconda3/envs/cp4
```

##### Installing additional python packages

The big advantage of using `conda` is that you can create a virtual environment that contains a specific set-up of `python` packages for a specific purpose. Just select your virtual environment `-n cp4` and the [package] you wish to install. 

```
conda install -n cp4 [package]
```

Don't forget to specify the virtual environment, because otherwise the package will be installed in the root `python` installation.


##### Deactivating/exiting the virtual environment

To end a virtual environment session, i.e. _deactivating_ or _exiting_, is easy. This will reset the `PATH` and `shell` to the base settings of macOS. 

```
conda deactivate
```

##### Deleting a virtual environment

You may want to delete a specific `conda` environment. You can do this by entering the following.

```
conda remove -n cp4 -all
```

##### Other useful commands

List all the `conda` environments available:

```
conda info --envs
```

Create new environment named as `envname`.

```
conda create --name envname
```

Remove environment and its dependencies.

```
conda remove --name envname --all
```

Clone an existing environment.

```
conda create --name clone_envname --clone envname
```


### Step 7: make a module for slideToolKit

Let's create a `modulefile` to make loading `slideToolKit` easy and fun.

Create a text file with the following contents.

```
help(
[[ slideToolKit(version 1.0) slideToolKit
]])

whatis("slideToolKit(version 1.0) slideToolKit")

local version = "1.0"

local base = "/hpc/local/$MY_DISTRO/$MY_GROUP/software/slideToolKit/" .. version 

conflict("slideToolkit")

prepend_path("PATH", base)

load("gnu-parallel/20170122")
prereq("gnu-parallel/20170122")

load("zlib/1.2.8")
prereq("zlib/1.2.8")

load("imagemagick/6.9.3-10")
prereq("imagemagick/6.9.3-10")

load("openslide/3.4.1")
prereq("openslide/3.4.1")

load("libdmtx/0.7.4")
prereq("libdmtx/0.7.4")

load("dmtx-utils/0.7.4")
prereq("dmtx-utils/0.7.4")

load("graphicsmagick/1.3.26")
prereq("graphicsmagick/1.3.26")

```

Save the text-file as `/hpc/local/CentOS7/dhl_ec/etc/modulefiles/slidetoolkit/version1.0.lua` in the `modulesfiles`-directory.

Restart your shell:

```
source $HOME/.bashrc
source $HOME/.bash_profile
```

You can now load your fresh `slideToolKit` installation:

```
module load slideToolKit/version1.0
```


## Cleanup, restart & you're done!
Source your `bash_profile`.

```
source ~/.bash_profile
```

And make sure you load the new modules:

```
module load anaconda/3-8.202105 slideToolKit
```

### Step 8: test the environment

And now you should not have any problem running the following script.

```
python slideToolKitTest.py
```

This will calculate your age, just for fun. But the most important is to check whether you have the right versions of `openslide`, `opencv` and `cellprofiler` installed. These should be the following.

```
Printing the installed versions.
* Python version:  3.8.12 | packaged by conda-forge | (default, Oct 12 2021, 21:50:38)
[Clang 11.1.0 ]
* OpenSlide version:  1.1.2
* OpenSlide library version:  3.4.1
* CellProfiler version:  4.1.3
```

--------------

<sup>_Inspired by_</sup>

<sup>https://www.pyimagesearch.com/2019/01/30/macos-mojave-install-tensorflow-and-keras-for-deep-learning/ <br>
https://medium.com/swlh/how-to-setup-your-python-projects-1eb5108086b1 <br>
https://towardsdatascience.com/how-to-successfully-install-anaconda-on-a-mac-and-actually-get-it-to-work-53ce18025f97 <br>
https://gist.github.com/rxaviers/7360908 <br>
https://github.com/CellProfiler/CellProfiler/wiki/Conda-Installation</sup>



