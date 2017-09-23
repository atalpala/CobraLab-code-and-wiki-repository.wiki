# Project information/motivation
Goal: develop an automated pipeline that uses machine learning algorithms to obtain clinical schizophrenia subgroups in a data-driven way, and train a classifier to predict these subgroups based on high-dimensional neuroanatomical features. 

# Steps to be taken in the project
1. Download data from schizconnect website
1. Check scan quality
1. Fix alignment issues
1. Preprocessing T1 scans: bpipe
1. Compute cortical surface and thickness maps from T1 images: CIVET
1. QC CIVET outputs
1. Cluster SAPS/SANS clinical information
1. Perform cluster stability analysis
1. Synchronize clinical and anatomical information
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

# Information for step 1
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
[[/images/T1_5.png|ALT T15]]

* T3+NC_SZ+SAPS_SANS_XC: 
    * NMorphCH: 193 imaging results and 2 assessments from 90 subjects
    * MCICShare: 116 imaging results and 2 assessments from 58 subjects
    * fBIRNPhaseII__0010: 407 imaging results and 2 assessments from 63 subjects
[[/images/T3.png|ALT T3]]

* T4+NC_SZ+SAPS_SANS_XC: 
    * fBIRNPhaseII__0010: 48 imaging results and 2 assessments from 15 subjects
[[/images/T4.png|ALT T4]]

Location of downloaded data:
/data/chamal/projects/atalpala/raw_data/from_Schizconnect_T1_NC_SZ_SAPS_SANS_XC/

# Information for step 2 & 3:
All information pertaining to converting MRIs to MINC file format and QC-ing scans is available here:
https://github.com/CobraLab/documentation/wiki/QC-and-fix-MRIs-converted-from-other-formats

For NUSDAST data, there were multiple, 2-4 acquisitions of MPRAGE for averaging. 

# Information for step 4:

# Information for step 6:
module load PyQC
PyQC.py {files}

