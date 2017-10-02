

## List of all Xmipp programs v3.0


### By Topic
#### Global parameters



*  [[Common_options]] Options that are common to all Xmipp's programs
*  [[FileFormats]] Description of most commonly used files by Xmipp's programs


---#### Interface



*  [[Apropos_v3]] Search the programs help and descriptions
*  [[Browser_v3]] Browse files in a directory
*  [[Mpi_run_v3]] Run commands in a parallel environment
*  [[Projections_explorerj_v3]] Visualize the projections as an angular distribution
*  [[Protocols_v3]] Create an Xmipp project
*  [[Showj_v3]] Display images, volumes, stacks, metadatas...etc, using [ImageJ](http://rsbweb.nih.gov/ij/) as graphical platform


#### Classification



*  [[Classify_analyze_cluster_v3]] Sort the images in a cluster according to their z-score in a PCA projection
*  [[Classify_compare_classes_v3]] Compare two sets of classes
*  [[Classify_evaluate_classes_v3]] Evaluate the quality of a class
*  [[Classify_kerdensom_v3]] Self-Organizing Map of a set of vectors
*  [[Classify_mpi_cl2d_v3]] Clustering 2D of a set of images [[#MPI]]
*  [[Classify_mpi_cl2d_core_analysis_v3]] Compute the core of a CL2D clustering [[#MPI]]
*  [[Ml_align2d_v3]] Perform 2D-alignment using a maximum-likelihood target function [[#MPI]]
*  [[Ml_refine3d_v3]] Perform 3D-alignment using a maximum-likelihood target function [[#MPI]]
*  [[Mlf_align2d_v3]] Perform 2D-alignment using a maximum-likelihood target function in Fourier space [[#MPI]]
*  [[Mlf_refine3d_v3]] Perform 3D-alignment using a maximum-likelihood target function in Fourier space [[#MPI]]
*  [[Ml_tomo_v3]] Align and classify 3D volumes with missing data regions in Fourier space [[#MPI]]


#### CTF



*  [[Ctf_correct_idr_v3]] Correct CTF using Iterative Data Refinement [[#MPI]]
*  [[Ctf_correct_wiener3d_v3]] Correct the CTF at the volume level using Wiener filtering
*  [[Ctf_create_ctfdat_v3]] Create CTFdat files from a selfile that contains image selfiles for each micrograph
*  [[Ctf_enhance_psd_v3]] Enhance power spectral density Thon rings
*  [[Ctf_estimate_from_micrograph_v3]] Estimate CTF and PSD from a micrograph
*  [[Ctf_estimate_from_psd_v3]] Estimate CTF from a PSD
*  [[Ctf_group_v3]] Generate CTF (or defocus) groups from a single CTFdat file
*  [[Ctf_phase_flip_v3]] Correct for the phase flip introduced by the CTF
*  [[Ctf_show_v3]] Sort PSDs and CTF estimates according to various criteria
*  [[Ctf_sort_psds_v3]] Sort PSDs and CTF estimates according to various criteria


#### Images



*  [[Image_align_v3]] Align a set of 2D images
*  [[Image_align_tilt_pairs_v3]] Align a set of tilted and untilted images
*  [[Image_convert_v3]] Image format converter
*  [[Image_find_center_v3]] Find the center of symmetry of an image or set of images
*  [[Image_header_v3]] Import/export and print image file headers
*  [[Image_histogram_v3]] Calculate histogram from a list of images/volumes
*  [[Image_operate_v3]] A simple images calculator, binary and unary operations [[#MPI]]
*  [[Image_rotational_pca_v3]] Make a rotational invariant representation of the image collection [[#MPI]]
*  [[Image_rotational_spectra_v3]] Computes the rotational spectrum of a set of images
*  [[Image_separate_objects_v3]] Separate a binary image/volume into its connected components
*  [[Image_sort_v3]] Sort a list of images so that one image is similar to its neighbours [[#MPI]]
*  [[Image_sort_by_statistics_v3]] Sort a list of images according to their statistics
*  [[Image_statistics_v3]] Min, max, average and standard deviation of images/volumes
*  [[Image_vectorize_v3]] Produce a vector from pixel values or an image from a vector
*  [[Micrograph_automatic_picking_v3]] Pick particles from a micrograph automatically
*  [[Micrograph_mark_v3]] Pick particles from a micrograph
*  [[Micrograph_particle_picking_v3]] Pick particles from a micrograph
*  [[Micrograph_scissor_v3]] Extract particles from a micrograph
*  [[Micrograph_tiltpair_picking_v3]] Pick particles from a micrograph


#### Metadatas



*  [[Metadata_convert_to_spider_v3]] Extract selfiles, angles, counts in a Spider docfile
*  [[Metadata_convert_22_emx_v3]] Extract selfiles, angles, counts in a Spider docfile
*  [[Metadata_histogram_v3]] Calculate 1D or 2D histograms from metadata columns
*  [[Metadata_import_v3]] Import text files into metadatas
*  [[Metadata_plot_v3]] Plot some values from metadata
*  [[Metadata_selfile_create_v3]] Create metadatas from patterns
*  [[Metadata_split_v3]] Split a metadata in several parts
*  [[Metadata_utilities_v3]] Operate with metadata


#### Phantoms and PDBs



*  [[Pdb_analysis_v31]] Analyze different features of a PDB
*  [[Pdb_nma_deform_v3]] Deform a PDB along the NMA modes
*  [[Phantom_create_v3]] Create a voxel phantom from mathematical features
*  [[Phantom_project_v3]] Project a voxel volume, PDB or geometrical description
*  [[Phantom_simulate_microscope_v3]] Simulate the effect of the microscope on ideal projections
*  [[Phantom_transform_v3]] Shift, scale or rotate a pdb or geometrical description


#### Angular assignment



*  [[Angular_class_average_v3]] Make class average images and corresponding selfiles from angular_projection_matching docfiles [[#MPI]]
*  [[Angular_continuous_assign_v3]] Locally refine an angular assignment using B-splines [[#MPI]]
*  [[Angular_discrete_assign_v3]] Angular assignment using wavelets
*  [[Angular_distance_v3]] Angular distance between two angular assignments
*  [[Angular_distribution_show_v3]] Show an angular distribution in postscript, chimera or as a histogram
*  [[Angular_neighbourhood_v3]] Which is the angular neighbourhood of a given image?
*  [[Angular_project_library_v3]] Create gallery of projections, specially thought for projection matching [[#MPI]]
*  [[Angular_projection_matching_v3]] Angular assignment in real space [[#MPI]]
*  [[Angular_rotate_v3]] Calculate the new Euler angles after applying a rotation
*  [[Nma_alignment_v3]] Compute deformation parameters according to a set of NMA modes [[#MPI]]


#### Tomography



*  [[Mrc_create_metadata_v3]] Produce a selfile valid for tomography
*  [[Tomo_align_tilt_series_v3]] Align a single tilt series
*  [[Tomo_detect_missing_wedge_v3]] Detect the orientation of the missing wedge
*  [[Extract_subvolume]] Extract subvolumes of the asymmetric parts of each subtomogram
*  [[Tomo_project_v3]] Project a voxel volume as if it were a single axis tomographic series
*  [[Tomo_remove_fluctuations_v3]] Remove illumination fluctuations, specially important in X-ray
*  [[Xray_import_v3]] Import a tilt series from the X-ray microscope
*  [[Xray_project_v3]] Project a voxel volume simulating a X-ray microscope [[#MPI]]
*  [[Xray_psf_create_v3]] Precompute the PSF for X-ray tomography


#### Transformations



*  [[Transform_add_noise_v3]] Add random noise to the input images
*  [[Transform_adjust_volume_grey_levels_v3]] Linear transformation of the grey values of a volume
*  [[Transform_center_image_v3]] Center a set of images (preferably with a good SNR, e.g., class averages)
*  [[Transform_downsample_v3]] Downsample a micrograph (not for volumes)
*  [[Transform_filter_v3]] Apply different type of filters to images or volumes.
*  [[Transform_geometry_v3]] Apply geometrical transformations to a set of images or volumes
*  [[Transform_mask_v3]] Apply a mask, create a mask, create a blank image and voxel counting [[#MPI]]
*  [[Transform_mirror_v3]] Apply flip around one of the main axis
*  [[Transform_morphology_v3]] Apply morphological filters to images or volumes
*  [[Transform_normalize_v3]] Normalize a set of images or volumes
*  [[Transform_range_adjust_v3]] Adjust the grey level values range
*  [[Transform_symmetrize_v3]] Symmetrize volumes or images
*  [[Transform_threshold_v3]] Threshold images/volumes or generate masks based on thresholds
*  [[Transform_window_v3]] Cuts or enlarges an image


#### Volumes



*  [[Volume_align_v3]] Align two volumes
*  [[Volume_center_v3]] Set the center of mass of a volume in the volume center
*  [[Volume_correct_bfactor_v3]] Enhance volume correcting by a B-factor
*  [[Volume_enhance_contrast_v3]] Enhance volume contrast
*  [[Volume_find_symmetry_v3]] Locates the orientation of a symmetry axis
*  [[Volume_from_pdb_v3]] Convert a pdb file into a volume
*  [[Volume_reslice_v3]] Reslice a volume from any face
*  [[Volume_segment_v3]] Build a binary mask for a single particle volume
*  [[Volume_to_pseudoatoms_v3]] Construct a pseudoatomic representation of a volume
*  [[Volume_to_web_v3]] Produce slices and orthogonal projections of a volume as jpeg
*  [[Reconstruct_art_v3]] Generate 3D reconstructions from projections using ART [[#MPI]]
*  [[Reconstruct_art_pseudo_v3]] Generate 3D reconstructions from projections using ART on pseudoatoms
*  [[Reconstruct_fourier_v3]] Generate 3D reconstructions using Fourier interpolation (arbitrary geometry) [[#MPI]]
*  [[Reconstruct_wbp_v3]] Generate 3D reconstructions using Weighted Back Projection [[#MPI]]
*  [[Resolution_fsc_v3]] Estimate high-resolution limit using FRC or DPR between 2 volumes
*  [[Resolution_ssnr_v3]] Estimate the 3D and volumetric Spectral Signal-to-Noise Ratio


#### MPI

Several programs that are memory and cpu intensive have a parallel version based on MPI. Usually =mpi_= is prefixed to the serial program's name. For example, if you want to run an MPI program in 10 nodes:

`mpirun -np 10 xmipp_mpi_program &lt;program_options&gt;`

Some MPI programs have an extra param`--mpi_job_size` that controls how the work is distributed between the different CPUs. Set it to a small number for large images and to a relatively high number for small images.

You can use the`--help` option for more details on each specific MPI program.


