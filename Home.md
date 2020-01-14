To process MRI data, it's best to have an understanding of the command line (typically [Bash](https://en.wikipedia.org/wiki/Bash_(Unix_shell))). You also need a computer with the relevant applications you will use. This guide will provide a broad introduction to structural and functional MRI analyses. This is a work in progress so a lot will change over time. It is not necessary to follow this order. Guide 2 is a better introduction than 1 so it might be preferable to start there.

1. [Beginner's Guide to Command Line Interface](https://github.com/neured/MRI_Guide/wiki/Introduction-to-the-Command-Line)
2. [More about the Command Line Interface](https://github.com/neured/MRI_Guide/wiki/More-Introduction-to-the-Command-Line)
3. [Introduction to bash scripting for neuroimaging](https://github.com/neured/MRI_Guide/wiki/Introduction-to-Bash-scripting-for-Neuroimaging)
4. Great source of neuroimaging tools and data: [NITRC](https://www.nitrc.org/top/toplist.php?type=downloads)
5. [Before you begin](#before-you-begin)
     * [macOS](#macos-1012)
     * [Linux](#linux)
     * [Windows 10](#windows-10)
6. [Sample of available MRI analysis tools](https://github.com/neured/MRI_Guide/wiki/MRI-Analysis-Tools)
7. Preprocessing and processing images
     * [MRI File Formats](https://github.com/neured/MRI_Guide/wiki/MRI-File-Formats)
     * [Download example test-retest multi-modal dataset](https://www.nitrc.org/projects/multimodal/)
     * [Alternative option for test-retest MRI data](https://www.nitrc.org/projects/nyu_trt)
     * [More public datasets](https://openneuro.org/)
     * [Convert DICOM to NIfTI](https://github.com/neured/MRI_Guide/wiki/Converting-Dicom-to-NIfTI)
     * [BIDS and dcm2bids](https://github.com/neured/MRI_Guide/wiki/BIDS-Format): Structuring your data sets
     * [Correct intensity nonuniformities (bias field)](https://github.com/neured/MRI_Guide/wiki/Bias-Field-Correction)
     * [Resample images to isotropic voxel size 1](preprocessing_resample)
     * [Brain Extraction and Tissue Segmentation](preprocessing_antscorticalthickness)

---------------------------------------

# Before You Begin

Neuroimaging computing is generally done on Linux or macOS. You may need to be **logged in as root or have administrative privileges to install many of these programs**, depending on the permissions of the directory on which you are installing. The following are specifics about operating systems I currently use to run neuroimaging analyses: 

# macOS

In order to have access to root user you have to directly enable the option, [for instructions refer to this page here](http://support.apple.com/kb/ht1528). You can also install a number of tools using the command line with superuser access: `sudo`. If you are on a university or company managed computer, it's a good idea to talk with your IT administrator before installing any software (if you have administrator access).

Before installing any neuroimaging software, there are some tools that are helpful to have on your computer first.

## XQuartz

[Download](https://www.xquartz.org) and install XQuartz, which is an X window system (underlying libraries for deploying some command line/Linux graphical user interfaces). 

## XCode Command Line Tools

You should install the XCode Command Line Tools before beginning any of these other tasks. Probably the easiest way to install these tools is to run the following command

`git --version`

If you don't have the command line tools installed it will prompt you to install them (requires admin access). You can also install XCode if you wish. I often use it when I'm writing scripts but there are many other options. The version of XCode will vary, depending on your OS version. Read more about [XCode](https://developer.apple.com/downloads/index.action#).

You can also install the Xcode command line tools using the following command

`xcode-select --install`

## Git

If you ran the command listed above, you have git installed. You can also visit [this link](https://github.com/neured/MRI_Guide/wiki/Install-Git) for more instructions, including for other operating systems.

## Text/Code Editor

While you can use TextEdit that's built into macOS, it has limitations because it is a pure text editor. It is fast and lightweight though so I use it for most of my quick work. Many people use Vim but it has a steep learning curve and is not user-friendly. I don't recommend it to novices.

One free cross-platform option is [Atom](https://atom.io/). Installation instructions for the Mac are [here](https://flight-manual.atom.io/getting-started/sections/installing-atom/#platform-mac). While this has more features than you'll need for simple Bash scripting, it gives you a solid platform to work on.

Another free option is [Visual Studio Code](https://code.visualstudio.com). There are many other options so explore a little to see which editor fits you and your needs. To find options perform a web search for `code editor`.

## Pip

[Pip](https://www.w3schools.com/python/python_pip.asp) is a package manager for [Python](https://www.python.org).

On macOS you can install it like this in Terminal

`easy_install pip`

Or, you might need to run it with administrator privileges

`sudo easy_install pip`

We will use this to install some neuroimaging software.

## Homebrew

[Homebrew](https://brew.sh/) is a general package manager for the command line in macOS. It allows some software to be easily installed and updated (it's essentially a command line version of the App Store).

Install it like this by pasting and running this in Terminal

`/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

Then you are ready to install applications/packages you might need.

Don't do this now but here's an example of how it is used to install.

`brew install eigen` (this is a dependency if you install [MRtrix](https://mrtrix.readthedocs.io/en/latest/installation/mac_install.html)).

Then later, if you want to make sure applications and packages are up-to-date you can run the following commands.

`brew update && brew upgrade`

If you want to make sure a particular package does not upgrade (could be important to make neuroimaging reproducible and even valid), you can "pin" it.

`brew pin mrtrix3`

# Linux

There are many 'flavors' of Linux. I strongly recommend using Debian or a Debian-based distribution. There are [many active ones](https://distrowatch.com/search.php?basedon=Debian&status=Active#distrosearch) to choose from. To simplify, I recommend Ubuntu, Mint, or Debian. Ubuntu is quite easy to use and learn. I strongly recommend you stick with versions of Ubuntu that have long-term support (LTS). The current LTS release is [18.04.3 (Bionic Beaver)](http://releases.ubuntu.com/18.04/). Some neuroimaging software might not work with newer OS versions (e.g., 18.10; I tried with 18.10 and while some tools worked well, others like FSL had issues). I recommend sticking with more stable Linux versions rather than the newest versions.

CentOS, Red Hat, and others work well but my experience is with Debian-based distributions so all my instructions are Debian(-based) specific. 

Similar base tools are recommended for Linux as for macOS. **Again these are Ubuntu/Debian specific**.

## Git

`sudo apt update`

`sudo apt install git`

Then make sure it's installed correctly

`git --version`

You should see output like `git version 2.17.1`

It's not necessary for our purposes but you can personalize some git environmental variables.

`git config --global user.name "Your Name"` (of course, replace "Your Name" and don't include the quotation marks)

`git config --global user.email "youremail@domain.com"` (replace "youremail@domain.com" and don't include the quotation marks)

## Pip

Installing pip is easy on Ubuntu

In Terminal run these commands

`sudo apt update`
`sudo apt install python-pip`

Then check if it installed correctly

`pip --version`

You should see output like this

`pip 9.0.1 from /usr/lib/python2.7/dist-packages (python 2.7)`

There is a newer version of Python (and pip) but we'll ignore that for now.

## NeuroDebian repositories

To simplify installation of some neuroimaging software in Linux, using the NeuroDebian repositories is helpful. You can enable NeuroDebian on your system by simply copying and pasting the following two commands into a terminal window. This will add the NeuroDebian repository to your native package management system, and you will be able to install neuroscience software the same way as any other package.

`wget -O- http://neuro.debian.net/lists/bionic.us-tn.full | sudo tee /etc/apt/sources.list.d/neurodebian.sources.list`
`sudo apt-key adv --recv-keys --keyserver hkp://pool.sks-keyservers.net:80 0xA5D32F012649A5A9`

Now you can update the package index and you are ready to install packages. Simply execute the following command in a terminal:

`sudo apt-get update`

You are ready to go – enjoy NeuroDebian!

For a complete list of packages available now, check [this link](http://neuro.debian.net/pkglists/toc_all_pkgs.html#toc-all-pkgs).

For example, if you wanted to install AFNI (not otherwise covered on this site, although its tools are useful), you could enter the following command

`sudo apt install afni`

Follow the prompts and it will shortly be installed.

# Windows 10

With the [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install-win10) activated and [Ubuntu](https://www.microsoft.com/store/p/ubuntu/9nblggh4msv6) installed you can use many common MRI applications. If you are using Windows it may be easier to log in as the Administrator for all of these downloads. If you are using a managed computer, you will likely need your IT administrator to install any software.

### Notes Regarding Windows

Some imaging programs (MANGO, dcm2nii, mricron, and some functions of ANTs) can be installed onto Windows easily but you will quickly find barriers between programs. The neuroimaging community likes to run things on Linux or macOS (although SPM runs well on Windows so many people who do only fMRI research use Windows). If you are interested in having these programs on your own computer I suggest a free installation of Linux. If you aren't fully committed to using just Linux you can run it in a [Virtual Machine](https://help.ubuntu.com/community/VirtualMachines) or partition your drive to [dual boot](https://hackernoon.com/installing-ubuntu-18-04-along-with-windows-10-dual-boot-installation-for-deep-learning-f4cd91b58557), which allows you to run Linux or Windows upon restarting your computer each time. [NeuroDebian](http://neuro.debian.net/) is a VM that can be installed and run without too much difficulty. I won't reproduce the installation instructions here.

Another option mentioned previously is with Windows 10 and the [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/wsl2-install). Follow those instructions to get this useful tool installed. Once you enable the WSL, you can easily install your Linux distribution of choice. There are some limitations to the WSL relative to a "pure" installation of Linux but it gives access to a number of the tools previously unusable in Windows. [Windows Subsystem for Linux Documentation](https://github.com/neured/MRI_Guide/wiki/Windows-Subsystem-for-Linux). For example, [here are the instructions for installing FSL in Widows 10](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FslInstallation/Windows). You have the option of using WSL or a light VM.

Now you should be able to follow most/all of the [instructions for Ubuntu](#linux).

# Recommended MRI and Useful Software
* For macOS: [Homebrew](https://brew.sh/)
* For macOS: [Horos](https://horosproject.org/), a DICOM viewer
* Cross-platform (macOS, Windows, Linux) DICOM viewer (also has other abilities): [Mango](http://ric.uthscsa.edu/mango/mango.html)
* [dcm2niix DICOM to NIfTI conversion](https://github.com/rordenlab/dcm2niix)
* [ITK-SNAP](https://github.com/neured/MRI_Guide/wiki/ITK-SNAP)
* Convert3D
* FSL
* FreeSurfer
* MRtrix
* MATLAB
* SPM
* CONN
* [Git](https://github.com/neured/MRI_Guide/wiki/Install-Git)
* CMake
* C++ Compiler
* Advanced Normalization Tools