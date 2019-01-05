How to Process MRI Images:

1. [Beginner's Guide to Command Line Interface](https://github.com/neured/MRI_Guide/wiki/Introduction-to-the-Command-Line)
2. [More about the Command Line Interface](https://github.com/neured/MRI_Guide/wiki/More-Introduction-to-the-Command-Line)
3. [NITRC](https://www.nitrc.org/top/toplist.php?type=downloads), a source for neuroimaging software and data.
4. [Before you begin](https://github.com/neured/MRI_Guide/wiki#before-you-begin)
     * Computer setup and Applications
5. Preprocessing and processing images
     * [MRI File Formats](https://github.com/neured/MRI_Guide/wiki/MRI-File-Formats)
     * [Download example test-retest multi-modal dataset](https://www.nitrc.org/projects/multimodal/)
     * [Alternative option for test-retest MRI data](https://www.nitrc.org/projects/nyu_trt)
     * [More public datasets](https://openneuro.org/)
     * [Convert DICOM to NIfTI](https://github.com/neured/MRI_Guide/wiki/Converting-Dicom-to-NIfTI)
     * [BIDS and dcm2bids](https://github.com/neured/MRI_Guide/wiki/BIDS-Format): Structuring your data sets
     * Correct intensity nonuniformities (bias field)
     * [Resample images to isotropic voxel size 1](preprocessing_resample)
     * [Brain Extraction and Tissue Segmentation](preprocessing_antscorticalthickness)
6. Hippocampus Segmentation
     * [Placing Landmarks](hpc_landmarks)

---------------------------------------

# Before You Begin

Neuroimaging computing is generally done on Linux or macOS. You may need to be **logged in as root to install many of these programs**, depending on the permissions of the directory on which you are installing. The following are specifics about operating systems I currently use to run neuroimaging analyses: 

# macOS (10.12+)

In order to have access to root user you have to directly enable the option, [for instructions refer to this page here](http://support.apple.com/kb/ht1528). You can also install a number of tools using the command line with superuser access: `sudo`. If you are on a university or company managed computer, it's a good idea to talk with your IT administrator before installing any software (if you have administrator access).

Before installing any neuroimaging software, there are some tools you should make sure are on your computer first.

## XCode Command Line Tools

You should install the XCode Command Line Tools before beginning any of these other tasks. Probably the easiest way to install these tools is to run the following command

`git --version`

If you don't have the command line tools installed it will prompt you to install them (requires admin access). You can also install XCode if you wish. I often use it when I'm writing scripts but there are many other options. The version of XCode will vary, depending on your OS version. Read more about [XCode](https://developer.apple.com/downloads/index.action#).

## Git

If you ran the command listed above, you have git installed. You can also visit [this link](https://github.com/neured/MRI_Guide/wiki/Install-Git) for more instructions, including for other operating systems.

## Text/Code Editor

While you can use TextEdit that's built into macOS, it has limitations because it is a pure text editor. It is fast and lightweight though so I use it for most of my quick work. Many people use Vim but it has a steep learning curve and is not user-friendly. I don't recommend it to novices.

One cross-platform option is [Atom](https://atom.io/). Installation instructions for the Mac are [here](https://flight-manual.atom.io/getting-started/sections/installing-atom/#platform-mac). While this has more features than you'll need for simple Bash scripting (we'll cover that later), it gives you a solid platform to work on.

There are many other options so explore a little to see which editor fits you and your needs. To find options perform a web search for `code editor`.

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

# [Ubuntu 18.04.1 (Bionic Beaver)](http://releases.ubuntu.com/18.04/)

# Windows 10

With the [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install-win10) activated and [Ubuntu](https://www.microsoft.com/store/p/ubuntu/9nblggh4msv6) installed you can use many common MRI applications. If you are using Windows it may be easier to log in as the Administrator for all of these downloads. If you are using a managed computer, you will likely need your IT administrator to install any software.

### Notes Regarding Windows

Some imaging programs (MANGO, dcm2nii, mricron, and some functions of ANTs) can be installed onto Windows easily but you will quickly find barriers between programs. The neuroimaging community likes to run things on Linux or macOS (although SPM runs well on Windows so many people who do only fMRI research use Windows). If you are interested in having these programs on your own computer I suggest a free installation of Linux. Ubuntu, Mint, Debian, CentOS, and others work well. Ubuntu is quite easy to use and learn. If you aren't fully committed to using just Linux you can run it in a [Virtual Machine](https://help.ubuntu.com/community/VirtualMachines) or partition your drive to [dual boot](https://hackernoon.com/installing-ubuntu-18-04-along-with-windows-10-dual-boot-installation-for-deep-learning-f4cd91b58557), which allows you to run Linux or Windows upon restarting your computer each time. [NeuroDebian](http://neuro.debian.net/) is a VM that can be installed and run without too much difficulty. I won't reproduce the installation instructions here.

Another option mentioned previously is with Windows 10 and the [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install-win10). Follow those instructions to get this useful tool installed. Once you enable the WSL, you can easily install your Linux distribution of choice. There are some limitations to the WSL relative to a "pure" installation of Linux but it gives access to a number of the tools previously unusable in Windows. [Windows Subsystem for Linux Documentation](https://github.com/neured/MRI_Guide/wiki/Windows-Subsystem-for-Linux)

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
* SPM12
* CONN
* [Git](https://github.com/neured/MRI_Guide/wiki/Install-Git)
* CMake
* C++ Compiler
* Advanced Normalization Tools