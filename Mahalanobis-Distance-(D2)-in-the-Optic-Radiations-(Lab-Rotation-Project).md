This is a Wiki of the methods used in a lab rotation project that examined variations of white matter microstructure in the optic radiations using Mahalanobis distance (D2) of DTI, NODDI and ODF scalars. The project also explored a possible link to differences in gender, age, visual acuity and contrast sensitivity.

# Background
There are relationships between brain structure and behavior as well as structural and functional variabilities across subjects. However, these studies mainly investigated variations in grey matter such as studies on cortical thickness and task performances. With regards to white matter (WM), a study reported that main trends of structural connectivity can predict task-related patterns of cortical activations (Thiebaut de Schotten and Forkel, 2020) which leads to the question how differences in white matter micorstructure relate to that finding. 
## Previous research in the NeuralABC lab
Previous work in the lab focused on correlations of WM microstructure with behavioral variables such as grip strength, dexterity, processing speed, executive function (work of Zaki Alasmar and Stephanie Tremblay). For their research they used (diffusion)MRI and behavioral data of the Human Connectome Project (HCP). Moreover, a tool to quantify differences in WM microstructure was developed in the lab: the MVCOMP toolbox. It makes use of a measure called Mahalanobis distance (D2) which is defined as the multivariate distance between a point and a distribution in which covariance between features is accounted for. Thus, D2 can be used to calculate the difference in WM microstructure (as obtained by DTI, NODDI and ODF scalars) that a voxel of a specific subject has with respect to the average WM microstructure of this voxel across the rest of the study sample and accounting for covariance of the individual DTI, NODDI and ODF scalars.
## The Lab Rotation Project
For this project we decided to focus on WM microstructure and vision. The HCP dataset allowed the analysis of two visual features: visual acuity and contrast sensitivity. Visual acuity is defined as the sharpness and clarity of vision and the ability to discern fine details. Contrast sensitivity in turn is defined as the ability to detect differences in luminance (brightness) between an object and its background. While quite some evidence exists regarding the neural mechanisms of both features in the optics of the eye and the visual cortex, barely anything is known about the relationship of WM micorstructure of major fiber tracts for visual information transmission and visual behavior. The most important fiber tract for vision are the optic radiations (OR) that are connecting the lateral geniculate nucleus of the thalamus (LGN) with the primary visual cortex (V1). Decreases in fractional anisotropy (FA; a measure of white matter integrity) were associated with higher age (Kruper et al., 2022), poor visual acuity in preterm children (Thompson et al., 2014) and abnormal visual acuity in optic pathway gliomas (de Blank et al., 2013). No studies were found that report about a relationship between WM microstructure of the OR and contrast sensitivity measures.
# Methods
Data collection and sharing for this project was provided by the MGH-USC Human Connectome Project (HCP; Principal Investigators: Bruce Rosen, M.D., Ph.D., Arthur W. Toga, Ph.D., Van J. Weeden, MD). HCP funding was provided by the National Institute of Dental and Craniofacial Research (NIDCR), the National Institute of Mental Health (NIMH), and the National Institute of Neurological Disorders and Stroke (NINDS). HCP data are disseminated by the Laboratory of Neuro Imaging at the University of Southern California. The HCP dataset includes dMRI and behavioral data of 1001 subjects that were acquired according to a standard dMRI scan protocol and preprocessed following the Minimal Preprocessing Pipeline as specified by the HCP. For further details please check the [HCP website](http://www.humanconnectomeproject.org/data/).
## Data Acquisition
The data acquisition process of the HCP dMRI dataset involved using a Siemens Connectom Skyra 3 Tesla scanner equipped with a 32-channel head coil. The imaging parameters included an echo time (TE) of 89.5 ms and a repetition time (TR) of 5520 ms. The field of view (FOV) was set to 210×180 mm, ensuring comprehensive coverage of the brain. To capture a wide range of diffusion-weighted information, a multi-shell approach was employed, consisting of b-values of 1000, 2000, and 3000 s/mm². The imaging resolution was set to 1.25 mm isotropic, providing high spatial fidelity. To adequately sample diffusion orientations, 90 uniformly distributed directions were acquired. Additionally, six volumes were acquired with a b-value of 0 to serve as reference images for subsequent processing and analysis.
## Minimal Preprocessing Pipeline
The minimal preprocessing pipeline applied several essential steps to the acquired data. Firstly, intensity normalization was performed on the b0 images to ensure consistent signal levels. Subsequently, correction methods were applied to address eddy current and susceptibility-induced distortions, as well as motion and gradient nonlinearity artifacts. The resulting images were then registered to the native structural space, utilizing a rigid transform and aligning them with the T1-weighted image. Tensor calculations were performed, allowing the derivation of diffusion tensor imaging (DTI) metrics such as fractional anisotropy (FA), mean diffusivity (MD), axial diffusivity (AD), and radial diffusivity (RD). To account for inter-participant variability, response functions for each tissue type were estimated and averaged across participants. Furthermore, orientation distribution functions (ODFs) were computed for each tissue type using a multi-shell multi-tissue constrained spherical deconvolution (CSD) approach. Finally, a bias field correction was applied to mitigate intensity variations across the image, followed by global intensity normalization to ensure consistency and comparability across the dataset. For further details on the Minimal Preprocessing Pipeline for dMRI data, please check the [HCP GitHub page](https://github.com/Washington-University/HCPpipelines).
## Software & Toolboxes
The analyses were carried out using Python and some minor linux bash scripting for generating the OR mask. The following toolboxes and packages were used: MVCOMP (developed in the lab), [MRTrix 3](https://mrtrix.readthedocs.io/en/latest/), [FSL](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/), [ANTs](http://stnava.github.io/ANTs/), [pandas](https://pandas.pydata.org/), [numpy](https://numpy.org/), [nibabel](https://pypi.org/project/nibabel/), [sklearn](https://scikit-learn.org/stable/index.html), [matplotlib](https://matplotlib.org/), [seaborn](https://seaborn.pydata.org/), [nilearn](https://nilearn.github.io/stable/introduction.html), [scipy](https://scipy.org/), [statsmodels](https://www.statsmodels.org/stable/index.html).
## Optic Radiations (OR) Mask
To create the mask of the OR fiber tract, it was decided to perform whole-brain tractography on the averaged fod maps that have been previously created in the lab using the preprocessed data. The resulting streamlines were filtered for tracts starting at the LGN and ending at V1. The atlas used for defining LGN and V1 is HCPex (Huang et al., 2022), which provides a reliable thalamus parcellation.
The project utilized tckedit from MRtrix to select the OR from the whole-brain tractogram based on a seed mask in LGN, a stop mask in V1 and an exclusion mask that consisted of manually defined midline, anterior, ventral and dorsal brain regions (using the ROI tool in mrview), as well as the posterior commissure. The resulting mask was masked with a previously generated 99% WM mask of the HCP subjects that only includes voxels that belong to white matter in 99% of the HCP subjects. This was done to reduce partial volume effects that would bias the D2 calculation.
## Mahalanobis Distance (D2)
D2 was calculated using the MVCOMP toolbox that has previously been generated in the lab. The distribution of the resulting D2 values were inspected for outliers. A subject was excluded from the study sample if 0.1% of the voxels had an unreasonably high d2-value of 5 or higher. For this project that was the case in n = 38 subjects which were excluded from the study sample. Based on the new sample of n = 963 subjects, D2 was recomputed. To make the D2 values more comparable to the behavioral scores, the D2 data was power transformed and z-standardized.
## Demographic & Behavioral Data
One aim of this study was to examine the relationship between WM microstructure in the OR with demographic variables such as age and sex.
## Regression Analyses
xxx
# Results
xxx
## Demographics
xxx
## Behavioral Variables
xxx
## D2 values
xxx
## Regression
xxx
# Discussion

# References
Avidan G, Harel M, Hendler T, Ben-Bashat D, Zohary E, Malach R. Contrast sensitivity in human visual areas and its relationship to object recognition. J Neurophysiol. 2002 Jun;87(6):3102-16. doi: 10.1152/jn.2002.87.6.3102. PMID: 12037211.

de Blank PM, Berman JI, Liu GT, Roberts TP, Fisher MJ. Fractional anisotropy of the optic radiations is associated with visual acuity loss in optic pathway gliomas of neurofibromatosis type 1. Neuro Oncol. 2013 Aug;15(8):1088-95. doi: 10.1093/neuonc/not068. Epub 2013 May 7. PMID: 23658320; PMCID: PMC3714157.

Groppo M, Ricci D, Bassi L, Merchant N, Doria V, Arichi T, Allsop JM, Ramenghi L, Fox MJ, Cowan FM, Counsell SJ, Edwards AD. Development of the optic radiations and visual function after premature birth. Cortex. 2014 Jul;56:30-7. doi: 10.1016/j.cortex.2012.02.008. Epub 2012 Mar 8. PMID: 22482694.

Huang CC, Rolls ET, Feng J, Lin CP. An extended Human Connectome Project multimodal parcellation atlas of the human cortex and subcortical areas. Brain Struct Funct. 2022 Apr;227(3):763-778. doi: 10.1007/s00429-021-02421-6. Epub 2021 Nov 17. PMID: 34791508.

Kruper J, Benson NC, Caffarra S, Owen J, Wu Y, Lee AY, Lee CS, Yeatman JD, Rokem A; UK Biobank Eye and Vision Consortium. Optic radiations representing different eccentricities age differently. Hum Brain Mapp. 2023 Jun 1;44(8):3123-3135. doi: 10.1002/hbm.26267. Epub 2023 Mar 10. PMID: 36896869; PMCID: PMC10171550.

Tamada T, Enatsu R, Saito T, Chiba R, Kanno A, Mikuni N. Visual networks: Electric brain stimulation and diffusion tensor imaging. Rev Neurol (Paris). 2023 Apr 21:S0035-3787(23)00918-9. doi: 10.1016/j.neurol.2022.12.011. Epub ahead of print. PMID: 37088608.

Thiebaut de Schotten M, Forkel SJ. The emergent properties of the connected brain. Science. 2022 Nov 4;378(6619):505-510. doi: 10.1126/science.abq2591. Epub 2022 Nov 3. PMID: 36378968.

Thompson DK, Thai D, Kelly CE, Leemans A, Tournier JD, Kean MJ, Lee KJ, Inder TE, Doyle LW, Anderson PJ, Hunt RW. Alterations in the optic radiations of very preterm children-Perinatal predictors and relationships with visual outcomes. Neuroimage Clin. 2013 Nov 28;4:145-53. doi: 10.1016/j.nicl.2013.11.007. PMID: 24371797; PMCID: PMC3871291.

Yu H, Xu F, Hu X, Tu Y, Zhang Q, Ye Z, Hua T. Mechanisms of Surround Suppression Effect on the Contrast Sensitivity of V1 Neurons in Cats. Neural Plast. 2022 Mar 8;2022:5677655. doi: 10.1155/2022/5677655. PMID: 35299618; PMCID: PMC8923783.



