These instructions are for Rocky8 on a high-performance computer cluster, such as the HPC at the UMC Utrecht. Any given HPC is usually managed and users do not normally have administrator rights. Therefore it is advised to install a distribution of `conda`. Another advantage is that using a virtual environment within an `conda`-installment would preserve versions of installed packages.

## Step 1: get `conda`
We require `conda` to have full control on the installation of required libraries and packages for `slideToolKit`, it will work with `python 3.7+`; we prefer `python 3.8+`. 


## Step 2A: update `conda`

Perhaps `conda` is already installed. Just make sure it is up-to-date and move to [Step 3]().

```
conda update -n base conda
```

## Step 2B-1: installation `conda`

There are multiple flavors of `conda`: `anaconda`, `miniconda`, or `mamba`. The former is famous and bloated; `miniconda` is a much lighter version which will work for most cases. `mamba` is a `C++` re-implementation of `conda` and (therefore) super-fast. Finding and updating packages is much faster, yet it has all the features that the 'regular' `anaconda` or `miniconda` have.
That said, it's really up to you. Whichever you choose, the same process as described below applies for each type of `conda`.

*Choose your `Conda`*
[`anaconda`](https://repo.anaconda.com/archive/Anaconda3-2021.05-Linux-x86_64.sh), this should be `Anaconda3-2021.05-Linux-x86_64`. 
[`miniconda`](https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh), this should be `Miniconda3-latest-Linux-x86_64`.
[`mamba`](https://github.com/conda-forge/miniforge/releases/latest/download/Mambaforge-Linux-x86_64.sh), this should be `Mambaforge-Linux-x86_64`. 

We prefer `mamba`.

```
wget https://github.com/conda-forge/miniforge/releases/latest/download/Mambaforge-Linux-x86_64.sh
```

Next execute the following code.


```
bash Mambaforge-Linux-x86_64.sh
```

And follow the instructions. 


## Step 2B-2: wrap-up installation

If you don't want `conda` to be loaded on startup, you can execute the following command. We advice you to initialize `conda` and let it load during startup/login.

```
conda config --set auto_activate_base false
```

If all is well, `conda` will have added something to your `.bashrc` that looks like this:

```
# >>> conda initialize >>>
# !! Contents within this block are managed by 'conda init' !!
__conda_setup="$('/hpc/local/$MY_DISTRO/$MY_GROUP/software/mambaforge3/bin/conda' 'shell.bash' 'hook' 2> /dev/null)"
if [ $? -eq 0 ]; then
    eval "$__conda_setup"
else
    if [ -f "/hpc/local/$MY_DISTRO/$MY_GROUP/software/mambaforge3/etc/profile.d/conda.sh" ]; then
        . "/hpc/local/$MY_DISTRO/$MY_GROUP/software/mambaforge3/etc/profile.d/conda.sh"
    else
        export PATH="/hpc/local/$MY_DISTRO/$MY_GROUP/software/mambaforge3/bin:$PATH"
    fi
fi
unset __conda_setup

if [ -f "/hpc/local/$MY_DISTRO/$MY_GROUP/software/mambaforge3/etc/profile.d/mamba.sh" ]; then
    . "/hpc/local/$MY_DISTRO/$MY_GROUP/software/mambaforge3/etc/profile.d/mamba.sh"
fi
# <<< conda initialize <<<
```

In this code `$MY_DISTRO` is the name of your server, for example `Rocky8` or `CentOS7`. `$MY_GROUP` is the name of your group on the server, for example `gendep`, or `depcardio`.


Don't forget to cleanup afterwards.

```
rm -v Mambaforge-Linux-x86_64.sh
```

## Step 3: restart your shell and check the installation

Restart your shell:

```
source $HOME/.bashrc
source $HOME/.bash_profile
```

You should now have your fresh `conda` installation in you path at startup. Simply check it by asking which `pip` is used.

```
which pip
```

This will return:

```
/hpc/local/$MY_DISTRO/$MY_GROUP/software/mambaforge3/bin/pip
```

### Step 4: installation slideToolKit
Download and install the latest version of the [`slideToolKit`](https://github.com/swvanderlaan/slideToolKit) from `GitHub`. First create and go to the git directory, then download the `slideToolKit`.

`/hpc/local/$MY_DISTRO/$MY_GROUP/software`: this is the folder where you are supposed to install software on your system.

```
mkdir -p /hpc/local/$MY_DISTRO/$MY_GROUP/software/ && cd /hpc/local/$MY_DISTRO/$MY_GROUP/software
```
```
if [ -d /hpc/local/$MY_DISTRO/$MY_GROUP/software/slideToolKit/.git ]; then \
		cd /hpc/local/$MY_DISTRO/$MY_GROUP/software/slideToolKit && git pull; \
	else \
		cd /hpc/local/$MY_DISTRO/$MY_GROUP/software/ && git clone https://github.com/swvanderlaan/slideToolKit.git; \
	fi
```

Add symbolic links in `~/bin/`. Now the slideToolKit will be availabe in your PATH. Adding the `slideToolKit` tools to your PATH makes it easier to acces the `slideToolKit` commands.

```
mkdir -p ~/bin/ && ln -s -f -v /hpc/local/$MY_DISTRO/$MY_GROUP/software/slideToolKit/slide* ~/bin/
```

### Step 5: install a virtual environment

Next you should create a _virtual environment_ within which we will install the required packages for **slideToolKit** and **CellProfiler**. We created a [`yml`](https://carpentries-incubator.github.io/introduction-to-conda-for-data-scientists/04-sharing-environments/index.html) which will setup a virtual environment and installs the required packages through `conda` and `pip3`. 
You can find the `yml` here: `[PATHTO]/slideToolKit/conda_yml/anaconda3_8_2021_05_cp413.v2.yml`.

Next enter the following.

```
conda env create -f anaconda3_8_2021_05_cp413.v2.yml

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
base                  *  /hpc/local/Rocky8/dhl_ec/software/Anaconda3_2021_05/
cp4                      /hpc/local/Rocky8/dhl_ec/software/Anaconda3_2021_05/envs/cp4
```

##### Installing additional python packages

The big advantage of using `conda` is that you can create a virtual environment that contains a specific set-up of `python` packages for a specific purpose. Just select your virtual environment `-n cp4` and the [package] you wish to install. 

```
conda install -n cp4 [package]
```

Don't forget to specify the virtual environment, because otherwise the package will be installed in the root `python` installation. You can use this to install any missing packages that are required, that you discovered above in [**Step 1**](https://github.com/swvanderlaan/slideToolKit/wiki/CentOS7%3A-Conda-version/#step-1-check-what-is-available-on-the-system). 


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


### Step 6: make a module for slideToolKit

Let's create a `modulefile` to make loading `slideToolKit` easy and fun.

Create a text file with the following contents.

```
help(
[[ slideToolKit(version 1.0) slideToolKit
]])

whatis("slideToolKit(version 1.0) slideToolKit")

local version = "1.0"

local base = "/hpc/local/$MY_DISTRO/$MY_GROUP/software/slideToolKit/" .. version 

conflict("slideToolKit")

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

Save the text-file as `/hpc/local/Rocky8/dhl_ec/etc/modulefiles/slideToolKit/version1.0.lua` in the `modulesfiles`-directory.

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

### Step 7: test the environment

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

### A note on installing with `mamba`
Installing through `mamba` works a bit different - so far I haven't been able to create a proper `.yml`-file to help with this. 

#### Step 1: get `mamba`
First, you'll need `mamba`. Download the right version for you system - here I used MacOSX-x86_64 because we use Rosetta2.

```
wget https://github.com/conda-forge/miniforge/releases/latest/download/Mambaforge-MacOSX-x86_64.sh --no-check-certificate
```

You might get a message regarding the certificates, hence the addition of `--no-check-certificate`. 

Next, install and following the instructions. Make sure to close and restart your Terminal-app once it's done.

```
bash Mambaforge-MacOSX-x86_64.sh
```

#### Step 2: create the `cp4` environment
Now you're ready to create the `cp4` environment.

```
mamba create --name cp4 python=3.8
```

#### Step 3: install the dependencies
We need quite a few packages to be able to (automatically) read barcodes on whole-slide images, run analyses, etc. We do this first.

```
mamba install --channel bioconda pip "numpy==1.*" matplotlib pandas openjdk scikit-learn mahotas gtk2 gtk3 "Jinja2==3.*" "inflect==5.*" "wxpython==4.*" "mysqlclient==1.*" "sentry-sdk==0.18.*" centrosome gensim FuzzyTM xarray python-javabridge bftools cairo freetype gettext giflib imagemagick java-jdk jpeg wmctrl zbar tclap
```

The `"` are important here.

#### Step 4: install `cellprofiler` and `opencv`
Finally, we're ready to install `cellprofiler` and `opencv` to handle and analyse WSI.

```
pip install "cellprofiler==4.1.3" arrow pathlib opencv-contrib-python "openslide-python>=1.1.2"
```

--------------

<sup>_Inspired by_</sup>

<sup>https://www.pyimagesearch.com/2019/01/30/macos-mojave-install-tensorflow-and-keras-for-deep-learning/ <br>
https://medium.com/swlh/how-to-setup-your-python-projects-1eb5108086b1 <br>
https://towardsdatascience.com/how-to-successfully-install-anaconda-on-a-mac-and-actually-get-it-to-work-53ce18025f97 <br>
https://gist.github.com/rxaviers/7360908 <br>
https://github.com/CellProfiler/CellProfiler/wiki/Conda-Installation</sup>


