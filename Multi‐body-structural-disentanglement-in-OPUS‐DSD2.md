In this tutorial, we will used the covid spike dataset to perform multi-body structural disentanglement, this dataset is available at . We will also use the masks deposited in to create required input files for opus-dsd2.

The required input files are listed as following:
input image stacks,
mask for the covid spike protein,
starfile with consensus refinement results,
masks for each body,
starfile defining relative movements between bodies.

Additionally, we should use ```dsd prepare_multi``` to extract poses from starfile consensus refinement results and create a mask parameter file. By executing

```
dsdsh prepare_multi expanded.star 256 1.098 4-bodies-tight-mask.star 4 --outmasks mask_cov --relion31
```

The mask parameters will be stored in ```mask_cov.pkl``` and in the same directory as ```4-bodies-tight-mask.star```.
The relative movement among bodies are defined in 4-bodies-tight-mask.star,
```
data_
loop_
_rlnBodyMaskName
_rlnBodyRotateRelativeTo
_rlnBodySigmaAngles
_rlnBodySigmaOffset
_rlnBodyReferenceName
Masks/mask1.mrc 2 10 2 Masks/ref1.mrc
Masks/mask2.mrc 1 15 3 Masks/ref2.mrc
Masks/mask3.mrc 1 15 3 Masks/ref3.mrc
Masks/mask4.mrc 1 15 3 Masks/ref4.mrc
```