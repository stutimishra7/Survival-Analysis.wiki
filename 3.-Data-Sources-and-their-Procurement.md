In the course of this project, multiple Data-Sources were referred and information was retrieved.

Proposed methodology is performed over various Cancers of TCGA-consortium and data has been downloaded from https://www.cbioportal.org/.
We tested our method on TCGA-Cancers like Breast, Lung, GBM and Ovarian, the files that were primarily used to form relevant data-set are:

**Clinical Patient Data**
This contains unique patient level clinical information like age, sex, overall survival status, overall survival months, cancer staging information and so that is required to do survival analysis of the patient. 

**Clinical Sample Data**
This file contains information for unique patients including TMB, MSI sensor score, detailed Cancer type, somatic status, tumor tissue site.

**Mutation Data**
This file contains generally bulk amount of data that corresponds to genes mutation information for patients like start and end position of chromosome, type pf mutation like SNP, DNP etc. This file contains multiple records for each patient corresponding to each mutation.

Above three files are merged with Patient ID as common key across them and relevant data-set is formed for analysis.

Links for the Data-download:

BREAST:https://www.cbioportal.org/study/summary?id=brca_tcga_pan_can_atlas_2018
LUNG:https://www.cbioportal.org/study/summary?id=luad_tcga_pan_can_atlas_2018
GBM:https://www.cbioportal.org/study/summary?id=gbm_tcga_pan_can_atlas_2018
OV:https://www.cbioportal.org/study/summary?id=ov_tcga_pan_can_atlas_2018

Apart from the above files, other data-sets were also used for additional help and complete analysis.

**Protein Network from String DB**
Information regarding protein-protein interactions can be found in the biological database and online resource STRING. The acronym "Search Tool for the Retrieval of Interacting Genes/Proteins" is represented by the name "STRING. Since, we are concerned with Gene level information in DB, this played an important role in the analysis. Here, gene of interest was input, and network of known and predicted interactions was obtained, this was important to apply random walk in the proposed approach. The data-set is downloaded from the link: https://string-db.org/cgi/download.pl

**Gene interaction list**
This list has been created based on the file obtained from String DB and running the R code for finding out the interaction score between genes.

**Gene list: Cosmic Data-base**
In terms of somatic mutations, COSMIC data-base offers a range of information that includes the kinds of mutations, their rates in various cancer types, and relevant specifics regarding genes and samples. The COSMIC database combines two-types of data: High Precision Data and Genome Wide Screen Data.

<img width="391" alt="image" src="https://github.com/sakshig26/Survival-Analysis/assets/104989737/8e40c9fc-3a65-4f1e-8c19-70ec7b9b3fcf">

Figure 1: https://cancer.sanger.ac.uk/cosmic/about

To form Input to our proposed model, Gene-list is downloaded from this data-base for GRCh37
https://cancer.sanger.ac.uk/cosmic/download




