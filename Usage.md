# Prerequisites
If you are using this software, you should be at the point in your analysis where you have:
* Preprocessed DWI, with tract-files of interest.
    * `.trk` or `.tck`; could be whole-brain or segmented bundles.
    * You might also have scalar maps (e.g., FA, MD, NODDI metrics; `.nii.gz`) that you want to get streamline values for.
* BINARY masks of ROIs, e.g. from fMRI GLM clusters.
    * Can be defined in volumetric space (`.nii.gz`) or surface space (`.gii` (preferred), `.mgz`,`.label`).
* _FreeSurfer_ `recon-all` outputs on the subject's anatomical image.
    * This is needed to create the GMWMI and project ROIs into the white matter.
* Functional ROIs should be in the same space as FreeSurfer outputs. If DWI is in a different space (e.g., rotated to ACPC like in _QSIPrep_), a transformation can be supplied to define the rotation between _FreeSurfer_ and DWI space (`--fs2dwi`).

## Recommendations for preparing data
We are drafting a paper about recommendations for neuroimaging acquisition and processing for FSuB analysis. Stay tuned!

# `extractor`
This is the primary function of the toolbox. The `extractor` function has three main use cases:
1. Deriving *all* streamlines that connect to an ROI.
    * Best-suited for looking at segmented bundles, as opposed to whole-brain tractograms.
```
subject="sub-XX" # Subject name as found in FreeSurfer subjects directory
tract="/path/to/AF_left.tck" # Tract to work with
tract_name="Left_Arcuate" # Descriptive tract name for file output names
roi1="/path/to/roi1.gii" # A binary ROI defined on the FreeSurfer surface
roi1_name="Left_IFG" # A descriptive ROI name for file output names
hemi="lh" # FreeSurfer hemi name corresponding to the ROI
out_dir="/path/to/outputs/"
fs_dir="/path/to/freesurfer/outputs/" # FreeSurfer subjects dir


extractor \
--subject $subject \
 --tract $tract \
 --tract-name $tract_name \
 --roi1 $roi1 \
 --roi1-name $roi1_name \
 --hemi $hemi \
 --out-dir $out_dir \
 --fs-dir $fs_dir
```
2. Deriving streamlines that connect a pair of ROIs.
    * Whole-brain or segmented bundles can work, depending on the ROI locations and sizes.
```
subject="sub-XX" # Subject name as found in FreeSurfer subjects directory
tract="/path/to/wholebrain.tck" # In this example we use a wholebrain tractogram
tract_name="Wholebrain" # Descriptive tract name for file output names
roi1="/path/to/roi1.gii" # A binary ROI defined on the FreeSurfer surface
roi1_name="Left_IFG" # A descriptive ROI name for file output names
roi2="/path/to/roi2.gii" # A binary ROI defined on the FreeSurfer surface
roi2_name="Left_STG" # A descriptive ROI name for file output names
hemi="lh" # FreeSurfer hemi name corresponding to the ROIs (see documentation for if rois are in different hemis)
out_dir="/path/to/outputs/"
fs_dir="/path/to/freesurfer/outputs/" # FreeSurfer subjects dir


extractor \
--subject $subject \
 --tract $tract \
 --tract-name $tract_name \
 --roi1 $roi1 \
 --roi1-name $roi1_name \
 --roi2 $roi2 \
 --roi2-name $roi2_name \
 --hemi $hemi \
 --out-dir $out_dir \
 --fs-dir $fs_dir
```
3. *Generating* streamlines that connect to the ROI(s) (see the `--generate` flag, FEATURE IS IN BETA).
```
subject="sub-XX" # Subject name as found in FreeSurfer subjects directory
wmfod="/path/to/wmfod.nii.gz" # White matter FOD image for tractography
roi1="/path/to/roi1.gii" # A binary ROI defined on the FreeSurfer surface
roi1_name="Left_IFG" # A descriptive ROI name for file output names
roi2="/path/to/roi2.gii" # A binary ROI defined on the FreeSurfer surface
roi2_name="Left_STG" # A descriptive ROI name for file output names
hemi="lh" # FreeSurfer hemi name corresponding to the ROIs (see documentation for if rois are in different hemis)
out_dir="/path/to/outputs/"
fs_dir="/path/to/freesurfer/outputs/" # FreeSurfer subjects dir

extractor \
--subject $subject \
 --generate \
 --wmfod $wmfod \
 --roi1 $roi1 \
 --roi1-name $roi1_name \
 --roi2 $roi2 \
 --roi2-name $roi2_name \
 --hemi $hemi \
 --out-dir $out_dir \
 --fs-dir $fs_dir

```
## All arguments
Please review the full argument space below:
```
❯ extractor -h
usage: extractor [-h] --subject sub-XXX (--tract /PATH/TO/TRACT.trk|.tck | --generate)
                 [--tract-name TRACT_NAME] --roi1 /PATH/TO/ROI1.mgz|.label|.gii|.nii.gz
                 [--roi1-name ROI1_NAME] [--roi2 /PATH/TO/ROI2.mgz|.label|.gii|.nii.gz]
                 [--roi2-name ROI2_NAME] [--hemi {lh|rh|lh,rh|rh,lh}]
                 [--fs-dir /PATH/TO/FreeSurfer/SUBJECTSDIR/] [--projfrac-params START,STOP,DELTA]
                 [--fivett /PATH/TO/5TT.nii.gz|.mif] [--gmwmi-thresh THRESHOLD]
                 [--skip-fivett-registration] [--skip-roi-projection] [--skip-gmwmi-intersection]
                 [--out-dir /PATH/TO/OUTDIR/] [--overwrite | --no-overwrite]
                 [--exclude-mask /PATH/TO/EXCLUDE_MASK.nii.gz|.mif]
                 [--include-mask /PATH/TO/INCLUDE_MASK.nii.gz|.mif]
                 [--streamline-mask /PATH/TO/STREAMLINE_MASK.nii.gz|.mif]
                 [--fs2dwi /PATH/TO/FS2DWI-REG.txt | --dwi2fs /PATH/TO/DWI2FS-REG.txt]
                 [--reg-type {mrtrix,itk}] [--search-dist DISTANCE]
                 [--search-type {forward,radial,reverse,end,all}]
                 [--sift2-weights /PATH/TO/SIFT2_WEIGHTS.csv|.txt] [--wmfod /PATH/TO/WMFOD.nii.gz|.mif]
                 [--n-streamlines N] [--tckgen-params /PATH/TO/PARAMS.txt] [--make-viz]
                 [--interactive-viz] [--img-viz /PATH/TO/BACKGROUND_IMG.nii.gz] [--orig-color R,G,B]
                 [--fsub-color R,G,B] [--roi1-color R,G,B] [--roi2-color R,G,B] [--roi-opacity OPACITY]
                 [--fsub-linewidth LINEWIDTH] [--axial-offset OFFSET] [--saggital-offset OFFSET]
                 [--camera-angle {saggital,axial}]

Functionally segments a tract file based on intersections with prespecified ROI(s) in gray matter.

options:
  -h, --help            show this help message and exit
  --subject sub-XXX     Subject name. This must match the subject name in the FreeSurfer folder.
  --tract /PATH/TO/TRACT.trk|.tck
                        Path to original tract file (.tck or .trk). Should be in DWI space. Must either
                        specify this or choose '--generate'.
  --generate            Generate an FSuB instead of extracting it from a tract file. Must either
                        specify this or input a file for '--tract'.
  --tract-name TRACT_NAME, --tract_name TRACT_NAME
                        Label for tract used in file names. Should not contain spaces. E.g., 'LeftAF'
                        or 'wholebrain'. Default is 'tract'.
  --roi1 /PATH/TO/ROI1.mgz|.label|.gii|.nii.gz
                        Path to first ROI file (.mgz, .label, .gii, or .nii.gz). File should be binary
                        (1 in ROI, 0 elsewhere).
  --roi1-name ROI1_NAME, --roi1_name ROI1_NAME
                        Label for ROI1 outputs. Default is roi1
  --roi2 /PATH/TO/ROI2.mgz|.label|.gii|.nii.gz
                        Path to second ROI file (.mgz, .label, .gii, or .nii.gz). If specified, program
                        will find streamlines connecting ROI1 and ROI2. File should be binary (1 in
                        ROI, 0 elsewhere).
  --roi2-name ROI2_NAME, --roi2_name ROI2_NAME
                        Label for ROI2 outputs. Default is roi2
  --hemi {lh|rh|lh,rh|rh,lh}
                        FreeSurfer hemisphere name(s) corresponding to locations of the ROIs, separated
                        by a comma (no spaces) if different for two ROIs (e.g 'lh,rh'). Required unless
                        --skip-roi-proj is specified.
  --fs-dir /PATH/TO/FreeSurfer/SUBJECTSDIR/, --fs_dir /PATH/TO/FreeSurfer/SUBJECTSDIR/
                        Path to FreeSurfer subjects directory. It should have a folder in it with your
                        subject name. Required unless --skip-roi-proj is specified. If not specified,
                        will be inferred from environment (e.g., `echo $SUBJECTS_DIR`).
  --projfrac-params START,STOP,DELTA, --projfrac_params START,STOP,DELTA
                        Comma delimited list (no spaces) of projfrac parameters for mri_surf2vol /
                        mri_label2vol. Provided as start,stop,delta. Default is --projfrac-
                        params='-1,0,0.05'. Start must be negative to project into white matter.
  --fivett /PATH/TO/5TT.nii.gz|.mif
                        Path to 5TT image (.nii.gz or .mif). Skips making it from FreeSurfer inputs.
                        This is used if you opt to intersect ROIs with the GMWMI, and/or an FSuB is
                        being generated (--generate).
  --gmwmi-thresh THRESHOLD, --gmwmi_thresh THRESHOLD
                        Threshold above which to binarize the GMWMI image. Default is 0.0
  --skip-fivett-registration, --skip_fivett-registration
                        If not specified, a registration (if supplied) will be applied to the 5TT and
                        GMWMI images. Specify this flag if your 5TT image is in DWI space, but
                        FreeSurfer and DWI inputs are not aligned.
  --skip-roi-projection, --skip_roi_projection
                        Skip projecting ROI into WM (not recommended unless ROI is already projected).
                        Default is to not skip projection. ROIs must already be in .nii.gz if this is
                        specified.
  --skip-gmwmi-intersection, --skip_gmwmi_intersection
                        Skip intersecting ROI with GMWMI (not recommended unless ROI is already
                        intersected). Default is to not skip intersection.
  --out-dir /PATH/TO/OUTDIR/, --out_dir /PATH/TO/OUTDIR/
                        Directory where outputs will be stored (a subject-folder will be created there
                        if it does not exist). Default is current directory.
  --overwrite, --no-overwrite
                        Whether to overwrite outputs. Default is to overwrite. (default: True)

Options for Streamline Masking:
  --exclude-mask /PATH/TO/EXCLUDE_MASK.nii.gz|.mif, --exclude_mask /PATH/TO/EXCLUDE_MASK.nii.gz|.mif
                        Path to exclusion mask (.nii.gz or .mif). If specified, streamlines that enter
                        this mask will be discarded. Must be in DWI space.
  --include-mask /PATH/TO/INCLUDE_MASK.nii.gz|.mif, --include_mask /PATH/TO/INCLUDE_MASK.nii.gz|.mif
                        Path to inclusion mask (.nii.gz or .mif). If specified, streamlines must
                        intersect with this mask to be included (e.g., a waypoint ROI). Must be in DWI
                        space.
  --streamline-mask /PATH/TO/STREAMLINE_MASK.nii.gz|.mif, --streamline_mask /PATH/TO/STREAMLINE_MASK.nii.gz|.mif
                        Path to streamline mask (.nii.gz or .mif). If specified, streamlines exiting
                        this mask will be truncated. Must be in DWI space.

Options for Registration:
  --fs2dwi /PATH/TO/FS2DWI-REG.txt
                        Path to MRTrix-ready or ANTs/ITK-generated registration for mapping FreeSurfer-
                        to-DWI space. Mutually exclusive with --dwi2fs.
  --dwi2fs /PATH/TO/DWI2FS-REG.txt
                        Path to MRTrix-ready or ANTs/ITK-generated registration for mapping DWI-to-
                        FreeSurfer space. Mutually exclusive with --fs2dwi.
  --reg-type {mrtrix,itk}, --reg_type {mrtrix,itk}
                        Registration software compatability for .txt files. Only set if the program
                        does not figure this out automatically.

Options Specific to Streamline Extractor:
  --search-dist DISTANCE, --search_dist DISTANCE
                        Distance in mm to search from streamlines for ROIs (float). Default is 3.0 mm.
                        Ignored if --search-type is 'end' or 'all'.
  --search-type {forward,radial,reverse,end,all}, --search_type {forward,radial,reverse,end,all}
                        Method of searching for streamlines (see documentation for MRTrix3
                        'tck2connectome'). Default is radial.
  --sift2-weights /PATH/TO/SIFT2_WEIGHTS.csv|.txt, --sift2_weights /PATH/TO/SIFT2_WEIGHTS.csv|.txt
                        Path to SIFT2 weights file corresponding to input tract. If supplied, the sum
                        of weights will be output with streamline extraction.

Options Specific to Streamline Generator:
  --wmfod /PATH/TO/WMFOD.nii.gz|.mif
                        Path to white matter FOD image (.nii.gz or .mif). Used as source for iFOD2
                        tracking.
  --n-streamlines N, --n_streamlines N
                        Number of streamlines per generated FSuB ('-select' param of tckgen). Should be
                        an even number. Default is 1000.
  --tckgen-params /PATH/TO/PARAMS.txt, --tckgen_params /PATH/TO/PARAMS.txt
                        Path to .txt file containing additional arguments for MRtrix tckgen, space-
                        delimited (e.g., -minlength X -maxlength X)

Options for Visualization:
  --make-viz, --make_viz
                        Whether to make the output figure. Default is to not produce the figure.
  --interactive-viz, --interactive_viz
                        Whether to produce an interactive visualization. Default is not interactive.
  --img-viz /PATH/TO/BACKGROUND_IMG.nii.gz, --img-viz /PATH/TO/BACKGROUND_IMG.nii.gz
                        Path to image to plot in visualization (.nii.gz). Should be in DWI space.
  --orig-color R,G,B, --orig_color R,G,B
                        Comma-delimited (no spaces) color spec for original bundle in visualization, as
                        fractional R,G,B. Default is 0.8,0.8,0.
  --fsub-color R,G,B, --fsub_color R,G,B
                        Comma-delimited (no spaces) color spec for FSuB bundle in visualization, as
                        fractional R,G,B. Default is 0.2,0.6,1.
  --roi1-color R,G,B, --roi1_color R,G,B
                        Comma-delimited (no spaces) color spec for ROI1 in visualization, as fractional
                        R,G,B. Default is 0.2,1,1.
  --roi2-color R,G,B, --roi2_color R,G,B
                        Comma-delimited (no spaces) color spec for ROI2 in visualization, as fractional
                        R,G,B. Default is 1,0.2,1.
  --roi-opacity OPACITY, --roi_opacity OPACITY
                        Opacity (0,1) for ROI(s) in visualization (float). Default is 0.7.
  --fsub-linewidth LINEWIDTH, --fsub_linewidth LINEWIDTH
                        Linewidth for extracted steamlines in visualization (float). Default is 3.0.
  --axial-offset OFFSET, --axial_offset OFFSET
                        Float (-1,1) describing where to display axial slice. -1.0 is bottom, 1.0 is
                        top. Default is 0.0.
  --saggital-offset OFFSET, --saggital_offset OFFSET
                        Float (-1,1) describing where to display saggital slice. -1.0 is left, 1.0 is
                        right. Default is 0.0.
  --camera-angle {saggital,axial}, --camera_angle {saggital,axial}
                        Camera angle for visualization. Default is 'saggital.'
 ```
## Outputs
### `anat`
1. `sub-XX_space-[DWI/FS]_desc-5tt.nii.gz`: Five tissue type image derived from FreeSurfer or preprocessed T1 inputs. Used to create the GMWMI image.
2. `sub-XX_space-[DWI/FS]_desc-gmwmi.nii.gz`: The Gray Matter White Matter Interface, in DWI or FreeSurfer space, depending on if registratino between the spaces was requested.
3. `sub-XX_space-[DWI/FS]_rec-binarized_desc-gmwmi.nii.gz`: The Gray Matter White Matter Interface that has been binarized at the `--gmwmi-thresh`.
### `dwi`
1. `sub-XX_[TRACT_NAME]_[ROI_NAME]_desc-fsub.tck`: The final FSuB
2. `sub-01_[TRACT_NAME]_[ROI_NAME]_desc-assignments.txt`: Which streamlines got assigned to the FSuB
3. `sub-01_[TRACT_NAME]_[ROI_NAME]_desc-connectome.txt`: Not relevant.
### `func`
1. `sub-XX_rec-vol2surf_space-[DWI/FS]_desc-[ROI_NAME].mgz`: Surface projected ROI (if input was volumetric)
2. `sub-XX_rec-surf2vol_space-[DWI/FS]_desc-[ROI_NAME].nii.gz`: ROI projected into white matter as volumetric mask
3. `sub-XX_rec-regridded_desc-[ROI_NAME].nii.gz`: ROI mask regridded to same resolution as GMWMI
4. `sub-XX_rec-intersected_desc-[ROI_NAME].nii.gz`: ROI mask intersected with GMWMI

## Visualize your outputs

After intersecting your functional regions of interest with your bundle, you can visualize the results using the `fury_viz` package. Here is a tutorial for how to use the package using the data from subj01 from the Natural Scenes Dataset (Allen et al., 2021). In this example, we are going to visualize the sub-bundle of the Arcuate Fasciculus that connects to mOTS-words, a region in high-level visual cortex that is selective for words compared to other categories of stimuli. The data to follow along with this example can be found on [OSF](https://osf.io/zf5q7/files/osfstorage#).

First you will need to import the `fury_viz` package from `fsub_extractor`.
```
from fsub_extractor.utils.fury_viz as fv
import pandas as pd
import os.path as op
```
Fury visualizations (https://fury.gl/latest/index.html) are “scenes” with “actors”. The `fury_viz` module has functions to define the actors for the scene, which will be the streamlines, ROIs, and underlying anatomy (as “slices”).

Let's start by defining some variables that we will use in the rest of the code.
```
sub='subj01'
hemi='lh'
output_dir="../"
```
We can define streamline actors to represent the bundle and sub-bundle using `define_streamline_actor`, which takes in a tck file, a path to a reference anatomy, a color and an optional opacity value and creates a fury object to represent the streamlines. 

Here we can define an actor for the entire bundle, the Arcuate Fasciculus, that we will render in red, with a low opacity value
```
tck=op.join(output_dir,sub,"dwi","sub-01_space-T1w_desc-preproc_dwi_space-RASMM_model-probCSD_algo-AFQ_desc-ARCL_tractography.tck") ref_anatomy=op.join(output_dir,sub,"anat","sub-01_desc-preproc_T1w.nii")
color=[1,0,0]

bundle_actor=fv.define_streamline_actor(tck, ref_anatomy, color, opacity=0.05)
```
We will create a second streamline actor to represent the sub-bundle of Arcuate Fasciculus that connects to our functional ROI, mOTS-words in white.
```
tck=op.join(output_dir,sub,"dwi","subj01_lh_AF_mOTS_words_demo_desc-fsub.tck") 
color=[1,1,1]

fsub_actor=fv.define_streamline_actor(tck, ref_anatomy, color, opacity=0.05)
```

Next, we will define an ROI actor to represent mOTS-words (the functional ROI that was used in the analysis) using `define_roi_actor`, which takes in a nifti file, a color, an optional opacity value, and an optional ROI value (for a nifti file where different values represent different ROIs).
```
path_to_roi=op.join(output_dir,"extractor_outputs",sub,"func","subj01_rec-label2vol_space-DWI_des-mOTS_words_demo.nii.gz")
color=[1,1,1]
roi_actor=fv.define_roi_actor(path_to_roi,color)
```
Finally, we define the slice actors, using define_slice_actor which will allow us to view the underlying anatomy. Slice actor takes in a reference anatomy (e.g., path to T1), view (‘sagittal’ or ‘axial’), and offset (by default the slice will be in the middle of the nifti image, -1 moves the slice to the bottom or left of the image, +1 moves the slice to the top or the right of the image).
```
sagittal_slice_actor=fv.define_slice_actor(ref_anatomy,view="sagittal",offset=-.1)
axial_slice_actor=fv.define_slice_actor(ref_anatomy,view="axial",offset=-0.35)
```
You can combine all of the actors you’ve defined using visualize_bundles. The only mandatory arguments are a list of streamline actors, and whether or not you want the visualization to be interactive (1 = interactive, 0 = static). All actors (streamline, roi, and slices) are expected to be a list, you can include multiple of each actor type in the final scene. Here we will create both axial and sagittal views.

```
interactive=0
streamline_actors=[bundle_actor,fsub_actor]

fname="axial.png"
fv.visualize_bundles(streamline_actors,interactive,[axial_slice_actor],
	[roi_actor],hemi=hemi,camera_angle='axial',filename=fname)

fname="sagittal.png"
fv.visualize_bundles(streamline_actors,interactive,[sagittal_slice_actor],
	[roi_actor],hemi=hemi,camera_angle='sagittal',filename=fname)
```
![axial](https://github.com/smeisler/fsub_extractor/assets/19805108/b248effe-11d7-4541-97ae-689dd6577552)
![sagittal](https://github.com/smeisler/fsub_extractor/assets/19805108/b7c7cc28-2cfc-4d90-a8eb-05408f957ba7)

# `streamline_scalar`
The `streamline_scalar` function can be used to find summary stats of a given scalar map (e.g. fractional anisotropy) within a given tract, as well as produce tract-profiles for these scalars along the length of the tract. This is a utility function that can be run after or independent from the `extractor` command.

As an example:
```
subject="sub-XX" # Subject name as found in FreeSurfer subjects directory
tract="/path/to/fsub.tck" # One of the outputs from FSuB extraction
scalar="/path/to/fa.nii.gz" # A scalar map to sample the tract on
scalar_name="Fractional_Anisotropy" # A binary ROI defined on the FreeSurfer surface
out_dir="/path/to/outputs/"

streamline_scalar \
 --subject $subject \
 --scalar_paths $scalar \
 --scalar_names $scalar_name \
 --out-dir $out_dir
```

## All Arguments
```
❯ streamline_scalar -h
usage: streamline_scalar [-h] --subject sub-XXX --tract /PATH/TO/TRACT.trk|.tck --scalar_paths
                         /PATH/TO/SCALAR1.nii.gz,/PATH/TO/SCALAR2.nii.gz... --scalar_names
                         SCALAR1,SCALAR2... [--n_points POINTS] [--out-dir /PATH/TO/OUTDIR/]
                         [--out-prefix PREFIX] [--overwrite | --no-overwrite]

Extracts tract-average and along-the-tract measures of input scalar metrics (.nii.gz) for a specified
streamline file (.tck/.trk).

options:
  -h, --help            show this help message and exit
  --subject sub-XXX     Subject name.
  --tract /PATH/TO/TRACT.trk|.tck
                        Path to tract file (.tck or .trk). Should be in the same space as the scalar
                        map inputs.
  --scalar_paths /PATH/TO/SCALAR1.nii.gz,/PATH/TO/SCALAR2.nii.gz..., --scalar-paths /PATH/TO/SCALAR1.nii.gz,/PATH/TO/SCALAR2.nii.gz...
                        Comma delimited list (no spaces) of path(s) to scalar maps (e.g.
                        /path/to/FA.nii.gz).
  --scalar_names SCALAR1,SCALAR2..., --scalar-names SCALAR1,SCALAR2...
                        Comma delimited list (no spaces) of names to scalar maps (e.g.
                        Fractional_Anisotropy). The number of names must match the number of scalar
                        paths
  --n_points POINTS, --n-points POINTS
                        Number of nodes to use in tract profile (default is 100)
  --out-dir /PATH/TO/OUTDIR/, --out_dir /PATH/TO/OUTDIR/
                        Directory where outputs will be stored (a subject-folder will be created there
                        if it does not exist). Default is current directory.
  --out-prefix PREFIX, --out_prefix PREFIX
                        Prefix for all output files. Default is no prefix.
  --overwrite, --no-overwrite
                        Whether to overwrite outputs. Default is to overwrite. (default: True)
```

## Outputs
To add!