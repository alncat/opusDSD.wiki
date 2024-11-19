In this tutorial, we will used the covid spike dataset to perform multi-body structural disentanglement, this dataset is available at https://pan.baidu.com/s/15UXAXSPcmBBmB3hYCCTgvA?pwd=zt87 . We will also use the masks deposited in to create required input files for opus-dsd2.

The required input files are listed as following:
input image stacks, all.mrcs
mask for the covid spike protein, mask.mrc
starfile with consensus refinement results, all.star
masks for each body, mask[1-4].mrc
starfile defining relative movements between bodies. 4-bodies-tight-mask.star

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