> NOTE: These instructions to install **slideToolKit** and **CellProfiler** through `anaconda` on macOS Big Sur (version 11.6.[x]), and macOS Monterey (version 12.0.[x]) are in the works.

A very easy and straightforward method to get **slideToolKit** and **CellProfiler** to work, is by creating a virtual environment using `anaconda` for whole-slide image analyses. This will also enable other approaches, _e.g._ deeplearning.

There are two assumptions, when using **slideToolKit** and **CellProfiler** on macOS. First, as **slideToolKit** was designed to work on bash, we expect bash to be the standard `shell`. Second, macOS doesn't come with some very useful command-line programs, therefore we expect `brew` to be installed. 

Please review the first chapter, **Setting up**, before going through the the second chapter.


## Chapter 1: Setting up

### Step 1: change to `bash`

Since macOS Catalina the standard `shell` of Terminal is `zsh`. I prefer `bash`. You can easily [change this](https://www.cyberciti.biz/faq/change-default-shell-to-bash-on-macos-catalina/).

List the available `shell` languages.

```
cat /etc/shells
```

Change the `shell` language to `bash`.

```
chsh -s /bin/bash
```

Make sure you close your Terminal to have the command take effect.


### Step 2: make some directories

Before you start, open a Terminal (or iTerm2) on your macOS. If you have it open make sure to go to the home directory. The following command will take you there (`cd` means _change directory_). 

```
cd $HOME
```


Make `.ssh` directory this is necessary to store some keys needed with `ssh` for the HPC, and Git to work.

```
mkdir .ssh
```

Also make sure you have the rights set correctly.

```
chmod -vR 0700 ~/.ssh
```

Copy the necessary files to this directory.

Make a `bin` directory, we will use this to make some softlinks to programs installed.

```
mkdir bin
```

Also make sure you have the rights set correctly.

```
chmod -vR 0777 ~/bin
```


### Step 3: get brew
Make sure you have [`brew`](https://brew.sh) installed.

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Also install these packages through `brew`; you will need them somewhere down the road.

```
brew install coreutils gnu-sed rename git gd libxml2 gdal libgit2 openblas curl geos findutils zlib boost gsl bison
```

Some packages for _deep learning_ with `python` and `r` on macOS.

```
brew install cmake pkg-config wget
brew install jpeg libpng libtiff openexr
brew install eigen tbb hdf5
```

Some package we use for genetics, and other 'big data' science.

```
brew install llvm samtools bcftools vcftools 
```

Some packages to use with [`CellProfiler`](https://cellprofiler.org) and [`slideToolKit`](https://github.com/swvanderlaan/slideToolKit). Make sure you follow the required guide to install `slideToolKit` if you need this.

```
brew install libharu imagemagick lzo opencv openslide libsvg
```

## Chapter 2: get anaconda

### Step 1a: install `anaconda`

We require `anaconda` to have full control on the installation of required libraries and packages for `slideToolKit`, it will work with `python 3.7+`. If you want to also use this environment for deeplearning with `TensorFlow` make sure you install the `python 3.7` version of `anaconda`, `TensorFlow` is not yet optimized for newer `python` versions.

If you have one of these versions already installed you can skip this step.

Make sure to download the right package from the official `anaconda` website: 

- [python 3.7](https://repo.anaconda.com/archive/Anaconda3-2019.03-MacOSX-x86_64.sh), this should be `Anaconda3-2019.03-MacOSX-x86_64`.
- [python 3.8](https://repo.anaconda.com/archive/Anaconda3-2021.05-MacOSX-x86_64.sh), this should be `Anaconda3-2021.05-MacOSX-x86_64`.


```
wget https://repo.anaconda.com/archive/Anaconda3-2021.05-Linux-x86_64.sh
```

Note that `wget` only works if you installed this via `brew` (see **Chapter 1**).


Next execute the following code (we assume you chose `python 3.8`).

```
bash ~/Downloads/Anaconda3-2021.05-MacOSX-x86_64.sh
```


### Step 1b: update `anaconda`


If `anaconda` is available, make sure it is up-to-date.

```
conda update -n base conda
```


```
wget https://repo.anaconda.com/archive/Anaconda3-2021.05-Linux-x86_64.sh
```

```
bash Anaconda3-2021.05-Linux-x86_64.sh
```

And follow the instructions. 

And don't forget to cleanup afterwards.

```
rm -v Anaconda3-2021.05-Linux-x86_64.sh
```

It could be that `anaconda` is constricting your `brew` installs, you can prevent this using [these instructions]().




If you don't want conda to be loaded on startup, you can execute the following command.

```
conda config --set auto_activate_base false
```


## Step 2: update conda

```
conda update -n base conda
```

install an virtual environment package

Next install the `virtual environment` package. 

```
pip3 install virtualenv virtualenvwrapper
```

Open up a `BBEdit` window to add in the following code to `.bashrc`.

```
open -a BBEdit $HOME/.bashrc
```

```
# virtualenv and virtualenvwrapper
export WORKON_HOME=$HOME/.virtualenvs
export VIRTUALENVWRAPPER_PYTHON=/usr/local/bin/python3
source /usr/local/bin/virtualenvwrapper.sh
```


## Step 5: create a virtual environment
Now we are ready to create a virtual environment.

```
mkvirtualenv deeplearning -p python3
```

We should also make sure to install all the required packages.

Make sure you `workon` the `deeplearning` environment.

```
workon deeplearning
```

Then install the required packages.

```
pip install -r /path/to/git-deeplearning/requirements.txt
```


## Step 6: test the environment
And now you should not have any problem running the following script.

```
python DLTest.py
```

To `deactivate` the `deeplearning` virtual environment simply type `deactivate deeplearning`.

## Step 7: get an image viewer up and running

We can use the build-in deep zoomer from `openslide` to view some images locally.

First install the openslide `git` in the designated `git` folder.

```
git clone https://github.com/openslide/openslide-python.git
```

Now you are ready to view some images locallly.

The basic command is like below, where `-Q` stands for the quality (`100`%) in this case, and `WSI_DIRECTORY` is the directory containing slides to show.

```
python deepzoom_multiserver.py -Q 100 WSI_DIRECTORY
```

So for example in our case it would be like this.

```
python ~/git/swvanderlaan/openslide-python/examples/deepzoom/deepzoom_multiserver.py -Q 100 ~/PLINK/analyses/expressscan/Projects/slideToolKit_Development/images/
  
```


--------------

_Inspired by_

https://www.pyimagesearch.com/2019/01/30/macos-mojave-install-tensorflow-and-keras-for-deep-learning/

https://medium.com/swlh/how-to-setup-your-python-projects-1eb5108086b1

https://towardsdatascience.com/how-to-successfully-install-anaconda-on-a-mac-and-actually-get-it-to-work-53ce18025f97


