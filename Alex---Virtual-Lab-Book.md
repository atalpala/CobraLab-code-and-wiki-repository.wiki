# Project information/motivation
Goal: develop an automated pipeline that uses machine learning algorithms to obtain clinical schizophrenia subgroups in a data-driven way, and train a classifier to predict these subgroups based on high-dimensional neuroanatomical features. 

# Steps to be taken in the project
1. Download data from schizconnect website
1. Check scan quality
1. Fix alignment issues
1. Preprocessing T1 scans: bpipe
1. Compute cortical surface and thickness maps from T1 images: CIVET
1. QC CIVET outputs
1. Synchronize clinical and anatomical information
1. Cluster SAPS/SANS clinical information
1. Compute statistical differences across groups
1. Perform cluster stability analysis
1. Supervised learning
    1. Feature engineering
        1. normalization
        1. feature reduction
        1. stratification
    1. k-NN
    1. RF
    1. SVM
1. Inter and intra- group demographic analysis
1. Explore differences between subjects classified correctly and those classified incorrectly

# Information for step 1: Download data from schizconnect website
http://schizconnect.org/

SchizConnect: Large-Scale Schizophrenia Neuroimaging Data Mediation & Federation

Schizconnect data info:
* Northwestern University SZ data and software tool (NUSDAST)
    * T1 (3D turbo FLASH and 3D MPRAGE)
    * AnalyzeTM format
    * 450 SZ, NC, and siblings
    * 2 year longitudinal follow-up
* University of California (fBIRN)
    * chronic SZ patients and age-matched controls were recruited from multiple sites and all performed the same diagnostic and symptom assessments and same fMRI study
    * Each subject is scanned twice within a 1 month period
* Northwestern University (NMorph)
    * longitudinal study examining the clinical, cognitive and neuroimaging data from SZ and controls at baseline and after 2-4 years
    * T1, T2, DTI, fMRI

Data queries:
* T1_1.5+NC_SZ+SAPS_SANS_XC: (Subject Diagnosis (DSM-IV): No_Known_Disorder OR Subject Diagnosis (DSM-IV): Schizophrenia_Broad) AND (Clinical Symptoms-Psychopathology: SANS OR Clinical Symptoms-Psychopathology: SAPS) AND (MRI Field Strength: 1.5) AND (MRI Protocol: T1.5) AND (MRI Visit: Cross-sectional)
* T3+NC_SZ+SAPS_SANS_XC: (Subject Diagnosis (DSM-IV): No_Known_Disorder OR Subject Diagnosis (DSM-IV): Schizophrenia_Broad) AND (Clinical Symptoms-Psychopathology: SANS OR Clinical Symptoms-Psychopathology: SAPS) AND (MRI Field Strength: 1.5) AND (MRI Protocol: T3) AND (MRI Visit: Cross-sectional)
* T4+NC_SZ+SAPS_SANS_XC: (Subject Diagnosis (DSM-IV): No_Known_Disorder OR Subject Diagnosis (DSM-IV): Schizophrenia_Broad) AND (Clinical Symptoms-Psychopathology: SANS OR Clinical Symptoms-Psychopathology: SAPS) AND (MRI Field Strength: 1.5) AND (MRI Protocol: T4) AND (MRI Visit: Cross-sectional)

Query results:
* T1_1.5+NC_SZ+SAPS_SANS_XC: 
    * fBIRNPhaseII__0010: 116 imaging results and 2 assessments from 25 subjects
    * MCICShare: 454 imaging results and 2 assessments from 146 subjects
    * NUSDAST: 895 imaging results and 2 assessments from 284 subjects

* T3+NC_SZ+SAPS_SANS_XC: 
    * NMorphCH: 193 imaging results and 2 assessments from 90 subjects
    * MCICShare: 116 imaging results and 2 assessments from 58 subjects
    * fBIRNPhaseII__0010: 407 imaging results and 2 assessments from 63 subjects

* T4+NC_SZ+SAPS_SANS_XC: 
    * fBIRNPhaseII__0010: 48 imaging results and 2 assessments from 15 subjects

Location of downloaded data:
/data/chamal/projects/atalpala/raw_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/

# Information for step 2 & 3: Check scan quality & Fix alignment issues
All information pertaining to converting MRIs to MINC file format and QC-ing scans is available here:
https://github.com/CobraLab/documentation/wiki/QC-and-fix-MRIs-converted-from-other-formats

fBIRN:
* raw data, imaging information, and demographic information location:
/data/chamal/projects/atalpala/raw_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/T1_5/fBIRN/
/data/chamal/projects/atalpala/raw_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/T3/fBIRN/
/data/chamal/projects/atalpala/raw_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/T4/fBIRN/

* useful scripts for conversion to .mnc format and fixing orientation:

    A useful script for converting all fBIRN Nifti files to MINC file format: 
    /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/changeToMinc/fBIRN/convertfBIRN.sh 

    To run the script:

    ```./convertfBIRN.sh```

    This dataset had the most orientation problems, and each site required a different set of fixes. Two scripts were written for each site to fix any orientation issues, a ```fix-site-site#.sh``` and a ```loop_site#.sh```. For example, site 13 will have the scripts: _fix-site-13.sh_ and _loop_13.sh_ . All of the scripts are located in the following folder:

    /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/changeToMinc/fBIRN

    The following command can be used to run the script for site number 13:

    ```./loop_13.sh 13```

    Each scan was also cleaned and centered prior to being ran through the bpipe pipeline. More information can be found in https://github.com/CobraLab/documentation/wiki/QC-and-fix-MRIs-converted-from-other-formats, but the generic set of commands is as follows: 

    ```MNIMODEL=/opt/quarantine/resources/mni_icbm152_nlin_sym_09c_minc2/mni_icbm152_t1_tal_nlin_sym_09c.mnc```

  
  ```MNI_MASK=/opt/quarantine/resources/mni_icbm152_nlin_sym_09c_minc2/mni_icbm152_t1_tal_nlin_sym_09c_mask.mnc```

    ```clean_and_center_minc.pl t1.mnc t1_cNc.mnc```

    To perform a thorough comparison, and ensure that all of the changes are correct, each MRI was also registered MNI space and compared to the atlas. This was done using the bestlinreg command.

    The form of the command is:

    ```bestlinreg_g -nmi -lsq12 -target_mask $MNI_MASK t1_cNc.mnc $MNIMODEL t1_cNc_reg.xfm t1_cNc_reg.mnc```

    Each MRI is checked against the atlas using:

    ```register t1_cNc_reg.mnc $MNIMODEL```

* final .mnc file locations: 

  
  /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/changeToMinc/fBIRN/T1_5_take2_fixed

  
  /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/changeToMinc/fBIRN/T3_take2_fixed

  
  /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/changeToMinc/fBIRN/T4_take2_fixed

NMorph:
* raw data, imaging information, and demographic information location:
    /data/chamal/projects/atalpala/raw_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/T3/NMorph/
* useful scripts for conversion to .mnc format:
    A useful script for converting all NMorph Dicom files to MINC file format: 
    /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/changeToMinc/NMorph/convertNMorph.sh
* final .mnc file locations: 
    /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/changeToMinc/NMorph/T3/DICOM
* some subjects had MRIs in Analyze file formats and were converted manually to Minc and stored here:
    /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/changeToMinc/NMorph/T3/Missing_converted_from_ANA

NUSDAST:
* raw data, imaging information, and demographic information location:
    /data/chamal/projects/atalpala/raw_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/T1_5/NUSDAST
* useful scripts for conversion to .mnc format:
    /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/changeToMinc/NUSDAST/FLASHconvert.sh
* For NUSDAST data, there were multiple, 2-4 acquisitions of MPRAGE for averaging. 
    averaged using antsRegistration-coregister-average-withN4.sh from minc-toolkit

    ```antsRegistration-coregister-average-withN4.sh average.mnc MPRAGE-1.mnc MPRAGE-2.mnc MPRAGE-3.mnc```
* final .mnc file locations: 
    /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/changeToMinc/NUSDAST/T1_5/FLASH
  
  /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/changeToMinc/NUSDAST/T1_5/MPR

# Information for step 4: Preprocessing T1 scans: bpipe
* bpipe ran according to the protocol described here: https://github.com/CobraLab/minc-bpipe-library
* fBIRN inputs and outputs:
    /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/bpipe_processed/fBIRN/T1_5/input_fixed/
    /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/bpipe_processed/fBIRN/T1_5/output_fixed/
    /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/bpipe_processed/fBIRN/T3/input_fixed/
  
  /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/bpipe_processed/fBIRN/T3/output_fixed
    /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/bpipe_processed/fBIRN/T4/input_fixed/
    /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/bpipe_processed/fBIRN/T4/output_fixed/
* NMorph inputs and outputs:
    /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/bpipe_processed/NMorph/3T/missing_input/
    /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/bpipe_processed/NMorph/3T/missing_output/
* NUSDAST inputs and outputs:
    /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/bpipe_processed/NUSDAST/T1_5/input_averages/
    /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/bpipe_processed/NUSDAST/T1_5/output_averages/
    /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/bpipe_processed/NUSDAST/T1_5/FLASH/input/
    /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/bpipe_processed/NUSDAST/T1_5/FLASH/output/

# Information for step 6 & 7: Compute cortical surface and thickness maps from T1 images: CIVET & QC CIVET outputs
* CIVET ran according to the protocol described here: https://github.com/CobraLab/documentation/wiki/Cortical-Thickness-&-Surface-Analysis-with-CIVET
* fBIRN inputs, outputs, and QC files:
  
  /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/CIVET/fBIRN/T1_5/fixed/input
    /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/CIVET/fBIRN/T1_5/fixed/output
    /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/CIVET/fBIRN/T1_5/fixed/QC/T1_5_fBIRN_QC_AT
    /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/CIVET/fBIRN/T3/fixed/input
    /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/CIVET/fBIRN/T3/fixed/output
    /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/CIVET/fBIRN/T3/fixed/QC/T3_fBIRN_QC_AT
    /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/CIVET/fBIRN/T4/fixed/input
    /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/CIVET/fBIRN/T4/fixed/output
    /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/CIVET/fBIRN/T4/fixed/QC/T4_fBIRN_QC_AT
* NMorph inputs, outputs, and QC files:
    /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/CIVET/NMorph/3T/input_fixed_naming/input
    /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/CIVET/NMorph/3T/input_fixed_naming/output
    /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/CIVET/NMorph/3T/input_fixed_naming/output/verify/NMorph_QC_AT
* NUSDAST inputs, outputs, and QC files:
    /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/CIVET/NUSDAST/averages/input
    /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/CIVET/NUSDAST/averages/output
    /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/CIVET/NUSDAST/averages/output/verify/NUSDAST_QC_AT
  
  /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/CIVET/NUSDAST/FLASH/input
    /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/CIVET/NUSDAST/FLASH/output
    /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/CIVET/NUSDAST/FLASH/output/verify/FLASH_SZ_AT_QC

    QC performed using:

    ```module load PyQC```

    ```PyQC.py {files}```

* Average Thickness and Surface Area from AAL atlas was also computed for each dataset using the protocol described here: https://github.com/CobraLab/documentation/wiki/Cortical-Thickness-&-Surface-Analysis-with-CIVET

    fBIRN:
  
  /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/CIVET/fBIRN/T1_5/fixed/fBIRN_T1_5_AAL.csv
  
  /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/CIVET/fBIRN/T3/fixed/fBIRN_T3_AAL.csv

    NMorph:
  
  /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/CIVET/NMorph/3T/input_fixed_naming/NMorph_AAL.csv

    NUSDAST averages & FLASH:
  
  /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/CIVET/NUSDAST/averages/AAL_script_outputfile.csv
  
  /data/chamal/projects/atalpala/processed_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/CIVET/NUSDAST/FLASH/AAL_values.csv

# Information for step 8: Synchronize clinical and anatomical information
* The following python code can be used to import SAPS/SANS data, demographic information, AAL atlas thickness information, and QC information for each subject and place it in one spreadsheet:
    /data/chamal/projects/atalpala/python/data_organization/NUSDAST_fBIRN_NMorph_data_organization.ipynb

    The following steps can be used to open this Jupyter Notebook:

    In the terminal, navigate to the folder: /data/chamal/projects/atalpala/python/data_organization/

    ```module load anaconda/4.3.0-python2.7```

    ```jupyter notebook --ip=127.0.0.1```

    Open the file entitled: NUSDAST_fBIRN_NMorph_data_organization.ipynb

# Information for step 9: Cluster SAPS/SANS clinical information
* Data driven unsupervised clustering (hierarchical clustering) was performed on SAPS/SANS data to identify subgroups of clinical presentation. The dendrogram in Figure 1 is produced by iteratively clustering together subjects based on similarity between their SAPS/SANS symptom scored. Correlation is used as the index to define similarity and average linkage is the clustering metric. If we draw a horizontal line across the dendrogram, depending on the vertical position, we cut the tree at different number of clusters. 

    The code that is used to produce this dendrogram is located here:

    /data/chamal/projects/atalpala/python/dendrogram/Dendrogram.ipynb

    Fig. 1

    [[/images/dendrogram.png|ALT figure1]]


# Information for step 10: Compute statistical differences across groups
* Vertex-wise cortical thickness comparison was performed between each of the three groups. The relevant R script is located here:

    /data/chamal/projects/atalpala/stats/stats_try.R

    Fig. 2

    [[/images/stats.png|ALT figure2]]

