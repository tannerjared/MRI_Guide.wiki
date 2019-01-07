Here is a list of various MRI software tools and helps to get you started analyzing data. This is not an exhaustive list but covers some popular freely available tools. Some of the tools below are more user-friendly than others but the tools below have great support from developers and users.

What kind of computer do you need to analyze MRI? Macs are great for most MRI analysis work. Linux can be more powerful but is more difficult to support. Depending on the particular analysis, however, Linux might be the best option. Windows is great for any Matlab-based tools (e.g., SPM) but many of the tools below are Linux and/or macOS native. The Windows 10 Anniversary Update added a way to use Linux bash (command line) tools; it works well for many tools but has limitations with others.

If you have at least a basic working knowledge of the command line (bash shell or similar), you will be more successful using the software listed below. There are many guides online to get you started.

If you need neuro software/tools or neuroimaging data, [NITRC is a great resource](https://www.nitrc.org). It’s one of the best places to start to see what tools are available.

[NeuroDebian](http://neuro.debian.net) is a Linux repository that provides a large collection of popular neuroscience research software for the Debian operating system as well as Ubuntu and other derivatives. Popular packages include AFNI, FSL, PyMVPA and many others.

# MR image viewers (could also be useful for creating manual regions of interest)
* [Horos (OS X/MacOS specific)](https://www.horosproject.org)
* [MRICron](https://www.nitrc.org/projects/mricron)
* [ITK-SNAP](http://www.itksnap.org/pmwiki/pmwiki.php)
* [3D Slicer (much more than just a viewer)](https://www.slicer.org)

# Structural T1 cortical and subcortical analyses
 
* FreeSurfer: http://freesurfer.net.
    * [Tutorials to get you started](http://surfer.nmr.mgh.harvard.edu/fswiki/Tutorials) 
         * [More tutorials](http://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial)
    * [Recordings of the FreeSurfer training course](https://www.youtube.com/channel/UCruQerP8aa-gYttXkAcyveA/videos)
* [FSL](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/)
    * [Tutorials to get you started](https://fsl.fmrib.ox.ac.uk/fslcourse/)
* [ITK-SNAP](http://www.itksnap.org/pmwiki/pmwiki.php?n=Main.HomePage)
    * [Tutorials to get you started](http://www.itksnap.org/pmwiki/pmwiki.php?n=Documentation.SNAP3)
* [Advanced Normalization Tools (ANTs)](http://stnava.github.io/ANTs/) provides many sophisticated tools for analyzing brain structure
    * Some guides are available [here](http://stnava.github.io/ANTs/) and [here](https://github.com/stnava/ANTs/wiki) and [here](http://stnava.github.io/ANTsDoc/)
 
# Functional MRI
* [SPM](http://www.fil.ion.ucl.ac.uk/spm/)
    * [Tutorials](http://www.fil.ion.ucl.ac.uk/spm/doc/)
    * [Courses](http://www.fil.ion.ucl.ac.uk/spm/course/)
* [CONN](https://www.nitrc.org/projects/conn)
    * [Tutorials to get you started](https://sites.google.com/view/conn/tutorials)
* [AFNI](https://afni.nimh.nih.gov)

# Diffusion MRI
* [FreeSurfer TRACULA](https://surfer.nmr.mgh.harvard.edu/fswiki/Tracula)
    * [Guides to get you started](https://surfer.nmr.mgh.harvard.edu/fswiki/Tracula#Tutorials)
* FSL has various diffusion tools
    * [FDT](https://users.fmrib.ox.ac.uk/~behrens/fdt_docs/)
    * [DTIFit](https://users.fmrib.ox.ac.uk/~behrens/fdt_docs)
    * [TBSS](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/TBSS/UserGuide)
    * [EDDY](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/eddy)
* [TrackVis and Diffusion Toolkit](http://trackvis.org/dtk/)
* [MRtrix](http://mrtrix.readthedocs.io/en/latest/#) 
* [ExploreDTI](http://www.exploredti.com)
* [Camino](http://www.camino.org.uk)