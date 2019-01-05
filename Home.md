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

Generally neuroimaging computing is done on Linux or macOS. You may need to be logged in as root to install many of these programs, depending on the permissions of the directory on which you are installing. The following are specifics about operating systems I currently use to run neuroimaging analyses: 

## macOS (10.12+)

You should install XCode first before beginning any of these other tasks. The version of XCode will vary, depending on your OS version. Read more about [XCode](https://developer.apple.com/downloads/index.action#).

In order to have access to root user you have to directly enable the option, [for instructions refer to this page here](http://support.apple.com/kb/ht1528). If you are on a university or company managed computer, it's a good idea to talk with your IT administrator before installing any software (if you have administrator access).

## [Ubuntu 18.04.1 (Bionic Beaver)](http://releases.ubuntu.com/18.04/)

## Windows 10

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