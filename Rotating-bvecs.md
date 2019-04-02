After using the old FSL tool eddy_correct, you should rotate your bvecs. One option is using the script fdt_rotate_bvecs.

`fdt_rotate_bvecs dwi.bvec dwi_ec_rot.bvec dwi_ec.ecclog`