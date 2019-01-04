My preferred tool is [dcm2niix](https://github.com/rordenlab/dcm2niix). That link provides installation and simple usage instructions. More complete instructions are available on the [NITRC website](https://www.nitrc.org/plugins/mwiki/index.php/dcm2nii:MainPage#General_Usage).

The minimal command line call would be <code>dcm2niix /path/to/dicom/folder</code>. However, you may want to invoke additional options, for example the call <code>dcm2niix -z y -f %p_%t_%s -o /path/ouput /path/to/dicom/folder</code> will save data as gzip compressed, with the filename based on the protocol name (%p) acquisition time (%t) and DICOM series number (%s), with all files saved to the folder "output". For more help see help: <code>dcm2niix -h</code>.

There are other options for converting as well. If you have FreeSurfer installed, you can use the [mri_convert](https://surfer.nmr.mgh.harvard.edu/fswiki/mri_convert) tool.

If you are working within MatLab, you can use [dicm2nii](https://www.mathworks.com/matlabcentral/fileexchange/42997-xiangruili-dicm2nii).