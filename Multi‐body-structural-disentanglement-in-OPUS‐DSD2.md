In this tutorial, we will used the covid spike dataset to perform multi-body structural disentanglement, this dataset is available at https://pan.baidu.com/s/15UXAXSPcmBBmB3hYCCTgvA?pwd=zt87 . We will also use the masks deposited in https://pan.baidu.com/s/15UXAXSPcmBBmB3hYCCTgvA?pwd=zt87 to create required input files for opus-dsd2. (If you didn't have access to the baidu disk, you can download data from EMPIAR-10492 and create masks by yourself using ChimeraX.  There is a tutorial with detailed process for creating masks in https://www.cryst.bbk.ac.uk/embo2019/pracs/RELION%20practical%20EMBO%202019_post%20practice.pdf .

# Prepare inputs from EMPIAR
If you cannot download those files from baidu disk, you can download the spike data from https://ftp.ebi.ac.uk/empiar/world_availability/10492/data/ . 

Note: **OPUS-DSD can also read image paths from starfile in Relion2 format, creating an mrcs is optional.**
You can downgrade the format of starfile using https://github.com/asarnow/pyem .
```
python ~/test/pyem/star.py job055_run_data.star job055_run_data_r2.star -r2
```

You can create a image stack using ```job055_run_data.star```,
If you have relion3.1 installed, the stack is created by using the command
```
relion_stack_create --i job055_run_data.star --o all --one_by_one
```
Then you get the ```all.star``` and ```all.mrcs```. Other input files are available at
https://drive.google.com/drive/folders/1K5XtjGtvyMjQ2Hgqk-kjOrm3dw7zgcJJ?usp=drive_link

# Required Input Files
The required input files are listed as following:
```
input image stacks: all.mrcs
mask for the covid spike protein: mask.mrc
starfile with consensus refinement results: all.star
masks for each body: mask[1-4].mrc
starfile defining relative movements between bodies: 4-bodies-tight-mask.star
```

# Symmetry Expansion
For the covid spike dataset, since the structure has C3 symmetry, we may perform symmetry expansion using Relion to get
```expanded.mrcs``` and ```expanded.star``` which are expanded according to C3.
The symmetry expansion can be performed by the command:
```
relion_particle_symmetry_expand --i all.star --o expanded.star --sym C3
```
We can then create a symmetry expanded image stacks using relion as well:
```
relion_stack_create --i expanded.star --o expanded --one_by_one
```

# Input Preparation

Next, we should use ```dsd prepare_multi``` to extract poses and ctfs from starfile containing consensus refinement results and create a mask parameter file. Put mask[1-4].mrc into '''Masks''' directory. By executing

```
dsdsh prepare_multi expanded.star 256 1.098 4-bodies-tight-mask.star 4 --outmasks mask_cov --relion31
```
The above command will output ```expanded_pos_euler.pkl```, which stores the pose parameters for each image, and ```expanded_ctf.pkl```, 
which stores the ctf parameters for each image.

Besides, the mask parameters which defines the rigid-body dynamics among subunits will be stored in ```mask_cov.pkl``` and in the same directory as ```4-bodies-tight-mask.star```.

The rigid-body dynamics are defined in 4-bodies-tight-mask.star,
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
The index for mutli-bodies starts from 1. Therefore, according to this starfile, the movement of the first body is defined in 
relative to the second body, while the movements of the remaining bodies are defined in relative to the first body. Namely, 
the rotational axis for the first body is the displacements between the center of masses (com) of the first body and the com of 
the second body.

<img width="578" alt="image" src="https://github.com/user-attachments/assets/77e24f56-46f2-4a56-ab37-b0d8588fc127" />

The masks and their numberings are shown in the figure above. Therefore, in this starfile, the translation of mask2 (S1) is defined in relative to the mask1 (S2) as it is indicated by the red arrows. The red arrows point from the center of mask1 to the center of mask2. The movement of mask2 will be calculated as the rotation of the red arrows starting from the center of mask1.

By contrast, the following command
```
dsdsh preapre expanded.star 256 1.098
```
will create input files for structural disentanglement without defining rigid-body dynamics.


# Training OPUS-DSD2

After data preparation, you now have the following files:

```
expanded.star 
expanded.mrcs #image stack
expanded_pose_euler.pkl #pose pickle file
expanded_ctf.pkl #ctf pickle file
mask.mrc #mask for covid spike structure
mask_cov.pkl #rigid body dynamics definitions
```
You can then train OPUS-DSD2 using the following command:
```
dsd train_multi /work/expanded.mrcs --ctf /work/expanded_ctf.pkl --poses /work/expanded_pose_euler.pkl -n 20 -b 12 --zdim 12 --lr 1.e-4 --num-gpus 4 --multigpu --beta-control 2. -o ./ -r /work/MaskCreate/job001/mask.mrc --split /work/pkls/sa-split.pkl --lamb 1. --bfactor 3.75 --downfrac 0.75 --valfrac 0.25 --templateres 208 --masks /work/mask_cov.pkl --zaffdim 4 --plot --accum-step 2
```
where ```--masks``` specifies the location of pickle file defining the rigid-body dynamics among different subunits, ```--zaffdim``` specifies the dimensions of dynamics latent space, ```--accum-step``` specifies the gradient accumulation step, which can help you achieve larger batch size using the same configuration.

If you didn't create an mrcs for image stack, you can use the following command:
```
dsd train_multi /work/expanded.star --ctf /work/expanded_ctf.pkl --poses /work/expanded_pose_euler.pkl -n 20 -b 12 --zdim 12 --lr 1.e-4 --num-gpus 4 --multigpu --beta-control 2. -o ./ -r /work/MaskCreate/job001/mask.mrc --split /work/pkls/sa-split.pkl --lamb 1. --bfactor 3.75 --downfrac 0.75 --valfrac 0.25 --templateres 208 --masks /work/mask_cov.pkl --zaffdim 4 --plot --accum-step 2
```
If you want to train with distributed data parallel, you can use the following command:

```
torchrun --nproc_per_node=4 -m cryodrgn.commands.train_multi_dist /work/expanded.star --ctf /work/expanded_ctf.pkl --poses /work/expanded_pose_euler.pkl -n 20 -b 12 --zdim 12 --lr 1.e-4 --num-gpus 4 --multigpu --beta-control 2. -o ./ -r /work/MaskCreate/job001/mask.mrc --split /work/pkls/sa-split.pkl --lamb 1. --bfactor 3.75 --downfrac 0.75 --valfrac 0.25 --templateres 208 --zaffdim 4 --accum-step 2
```
The above command is faster compared to ```dsd train_multi```.

By contrast, the following command:
```
dsd train_multi /work/expanded.mrcs --ctf /work/expanded_ctf.pkl --poses /work/expanded_pose_euler.pkl -n 20 -b 12 --zdim 12 --lr 1.e-4 --num-gpus 4 --multigpu --beta-control 2. -o ./ -r /work/MaskCreate/job001/mask.mrc --split /work/pkls/sa-split.pkl --lamb 1. --bfactor 3.75 --downfrac 0.75 --valfrac 0.25 --templateres 208 --zaffdim 4 --plot --accum-step 2
```
or
```
dsd train_multi /work/expanded.star --ctf /work/expanded_ctf.pkl --poses /work/expanded_pose_euler.pkl -n 20 -b 12 --zdim 12 --lr 1.e-4 --num-gpus 4 --multigpu --beta-control 2. -o ./ -r /work/MaskCreate/job001/mask.mrc --split /work/pkls/sa-split.pkl --lamb 1. --bfactor 3.75 --downfrac 0.75 --valfrac 0.25 --templateres 208 --zaffdim 4 --plot --accum-step 2
```

will train OPUS-DSD2 without modelling rigid-body dynamics. The only difference lies in the ```--masks``` argument. 

# Analyzing Latent Spaces
The training of OPUS-DSD2 can generate two latent spaces, composition latent space and dynamics latent space. 
The analysis can be performed by
```
dsdsh analyze . 15 10 16
```
which perform pc analysis for up to the first 10 components and kmeans clustering with 16 classes, for the 15th epoch.
The analysis will generate two folders, analyze.15 and defanalyze.15, which contains results for composition latent space and 
dynamics latent space, respectively.
An example umap visualization of the composition latent space is shown below,

<img width="190" height="142" alt="image" src="https://github.com/user-attachments/assets/e9ac843d-c9c6-442f-ab77-5566946ecd50" />

An example umap visualization of the dynamics latent space is shown below,

<img width="640" height="480" alt="image" src="https://github.com/user-attachments/assets/146df1df-fb68-4002-a12e-a23556eeb888" />

The density maps at the centroids of Kmeans cluster can be reconstructed by the commmand,
```
dsdsh eval_vol . 15 kmeans 16 1.6
```
<img width="422" height="373" alt="image" src="https://github.com/user-attachments/assets/4206f308-2798-4c67-9b0c-635b32380012" />

The dynamics latent space can be traversed to reconstruct the rigid-body dynamics. Since the dynamics is assumed to be independent from composition, you can select an arbitrary class in composition latent space as the template volume. The dynamics will then generated by applying the deformations from dynamics decoder to the selected template. For example, the following command
```
dsdsh eval_vol . 15 dpc 1 1.6 --kmeans 20 --dfk 5 --masks ../mask_cov.pkl
```
reconstruct the dynamics along first principal component of the dynamics latent space, using the class 5 in the kmeans clustering result 
as the template conformation. The following figure shows the dynamics along DPC1 and DPC2,

<img width="795" height="425" alt="image" src="https://github.com/user-attachments/assets/e3840b5a-ae94-4853-9cd8-234b8fc8b192" />


https://github.com/user-attachments/assets/676ec91d-8b70-4539-b0cb-ba2fe112362a


The composition latent space can be traversed to reconstruct other changes. For example, the following command
```
dsdsh eval_vol . 15 pc 3 1.6
```
reconstruct the change along third principal component of the composition latent space.

https://github.com/user-attachments/assets/aa21e1e6-740a-4d59-a655-91f283f90633


For further analyses, if you want to skip the lengthy umap process, just use

```
dsdsh analyze . 15 12 30 --skip-umap
```
The analysis time will be shortened.

If you want to get the images for each class, you can use the command
```
dsdsh parse_pose expanded.star 256 1.098 . 12 30
```
This command will split the expanded.star to 30 files, each corresponding to the images for a class, and store them in 
```analyze.30/kmeans30/pre*.star```.