# Methodology continued

In this work, proposed methodology has lots of novelty in terms of type of data that is being dealt, random walk score data for each gene and for each unique patient that is fed into the deep neural network as well as inclusion of the clinical information like Age, Tumor mutation burden, MSI sensor score. The whole methodology is divided into three major modules:

1. Random walk module
1. Deep Neural Network module
1. Survival Analysis Module

![proposed](https://github.com/sakshig26/Survival-Analysis/assets/104989737/a72d0271-2520-4475-b95b-fe4fdad047e5)

Fig: Overview of proposed Methodology

**Step 1:** TCGA-cancer Data is downloaded and processed from the https://www.cbioportal.org/. Relevant files (sample, mutation and clinical) were merged and requirement specific data-set was being formed.

**Step 2:** Exploratory data-analysis is being done on the merged data and graphs are being drawn to study information like gender, smoking history, staging information, missing values, statistics of data etc.

**Step 3:** In this step, seed for Random walk module is being formed by finding out mutated genes for each unique patient. This list look below where P1,P2,P3 signifies patient id and other columns specifies genes mutated from TCGA-Data:

<img width="527" alt="image" src="https://github.com/sakshig26/Survival-Analysis/assets/104989737/572f68b1-f646-4cbe-b025-50d9a02e4bb4">

**Step 4: Random Walk Module**
This step is very important and novel part of the proposed methodology.

A path made up of a succession of random steps is described mathematically as a random walk. Every step is decided by chance, A walker begins at a certain location on a line in a one-dimensional random walk, and they have an equal chance of moving left or right. The total number of steps the walker has taken up to that point determines their position at any particular time. A walker in a two- or three-dimensional random walk has an equal chance of moving in each direction. In the proposed methodology, Random walk module takes "mutated genes list" for each patient and runs the Random walk on the regulatory gene network from string data-base and gives the relevance score of each gene with respect to the seed that is an intermediate output and looks like this.

<img width="160" alt="image" src="https://github.com/sakshig26/Survival-Analysis/assets/104989737/883aaf46-f064-4090-8e38-101d085d5dc7">

Fig: Snippet of intermediate output obtained

Once, Random walk is ran for all for seeds, entire matrix of unique Random walk score for each gene present in the mutated gene list and for each patient is obtained that has :

**Number of rows** : number of unique patients

**Number of columns**: number of genes present in the Cosmic data-base genes list.

<img width="583" alt="image" src="https://github.com/sakshig26/Survival-Analysis/assets/104989737/f73e61a3-1669-476d-823f-1ee934c42af9">

Fig: Unique RWR score matrix of genes

This matrix is further split into train, test and validation to prepare module for next module.

**Step 5 :** Data Preparation for Deep Neural Network module
 To the matrices obtained above, some piece of information is appended so that it can be fed into the proposed architecture. The information include:
1. Overall Survival Months
1. Overall Survival Status
1. Age
1. TMB-Tumor Mutation Burden
1. MSI Sensor Score

These additional information is quite beneficial for Cox-PH model for finding out prognostic Index.

This statistical method is employed to examine the correlation between an individual's survival time and one or more predictor variables when the proportional hazards assumption is true, the Cox Proportional-Hazards model is especially helpful because it does not make any assumptions about the survival time distribution. The Cox model makes the assumption that the hazard ratios between any two people remain constant across time, and the hazard function depicts the instantaneous failure rate at any given time. The output of this module is prognostic Index that act as input to the last model that is survival analysis.

**Prognostic Index**
A prognosis index, which can also be used to assess the risk or probability of a specific result, is a numerical summary of data from numerous prognostic factors. It is sometimes referred to as a prognostic score or prognostic model. Prognostic factors are characteristics linked to the probability of a particular event or result, like the recurrence, progression, or survival of a disease.

**Detailed Architecture of Deep Neural Network Model**

**Step 6:** Survival Analysis Model

Using lifetime data, the Kaplan-Meier estimator is a non-parametric technique for estimating the survival function. Analyzing time-to-event data, such as the interval between a patient's occurrence of a specific event (e.g., death, relapse), is a common use in medical research and other domains. 

The prognostic Index obtained from above is given to Kaplan-Meier along with time-to-event data and event type to find overall survivability of the patients. Based on threshold set for median value of PI, two groups are formed for the patients: one below and one above threshold and survival curves are obtained and p-value that signifies survival probabilities are also obtained.

![Screenshot 2023-07-31 211834](https://github.com/sakshig26/Survival-Analysis/assets/104989737/12c31e10-d93b-4cb9-a36e-30ead095f9f1)

Fig: An example of Survival curve obtained for two group of patients


# RWR significance

When analyzing survival data, random walk scores can be quite useful, especially when examining the significance of certain genes or characteristics in predicting survival outcomes. To determine how long it will take for an event of interest—such as death or relapse—survival analysis is frequently employed in biological research. Random walk scores have the following applications in survival analysis:

**Identifying Prognostic Genes:**
Genes can be ranked according to their significance in biological networks using random walk scores. Genes that are key to the network and possibly important for the underlying biological processes may be indicated by high random walk scores. The correlation between random walk scores and survival times can be used to identify prognostic genes, which are linked to survival outcomes.

**Feature Selection for Survival Models:**
In survival models, random walk scores can be used as features. Traditional survival models can perform better when network-based scores are used because they capture the intricate relationships and interconnections between genes. The genes that provide the greatest information on survival outcomes can be found using feature selection strategies.

**Network-Based Stratification:**
Using the random walk scores of pertinent genes to stratify patients can result in more homogeneous groupings with unique survival patterns. By identifying patient subgroups with similar underlying biological traits, this could enhance personalized medicine techniques and assist customize treatment plans.

**Validation of Predictive Models:**
Using the proper validation approaches, assess the predictive ability of survival models that include random walk scores. The generalizability of the models can be evaluated using split-sample validation or cross-validation, verifying that they function well on fresh, untested data.

**Integration with Clinical Data:**
To create complete survival models, incorporate clinical and demographic data with random walk scores. A more comprehensive understanding of the variables impacting survival outcomes may be possible through the combination of molecular information with clinical data.

**Network-Based Biomarker Discovery:**
Focus on genes associated with high random walk scores and survival outcomes to find possible biomarkers. Decisions about prognosis, diagnosis, and treatment may be affected clinically by these biomarkers.

Understanding Biological Mechanisms:
Look into the physiological processes or roles linked to genes that have high random walk scores. This can direct further experimental research and offer insights into the underlying mechanisms impacting survival outcomes.

Dynamic Assessment of Gene Importance:
Examine how random walk scores have changed over time to get a sense of how the significance of genes for survival prediction may alter. Dynamic assessments may reveal genes with distinct effects at different phases of the evolution of a disease, and they can be especially pertinent in longitudinal studies.

**How Survival rates are impacted without Random walk?**
1. Without incorporating random walk scores or network-based features, traditional survival analysis methods may focus solely on clinical and demographic variables or simple molecular features like gene expression levels or genetic mutations. 

1. Limited Understanding of Network Dynamics:

1. Traditional survival analyses might treat genes as independent variables, neglecting their interactions and dependencies.

1. Survival analyses that do not incorporate network-based features may identify prognostic genes based solely on their individual association with survival outcomes. 

1. Without leveraging network information, the stratification of patient subgroups may be less precise.

1.  Ignoring random walk scores may limit the ability to tailor interventions based on the network properties of genes, potentially missing opportunities for more effective and personalized treatments.

**To validate importance of random walk scores in survival analysis**, following tests are performed on TCGA-BRCA data-set:

<img width="313" alt="image" src="https://github.com/stutimishra7/Survival-Analysis/assets/104989737/85771a2e-7919-46fc-bc54-526a7b8674be">

Fig 1: Heat map showing correlation among RWR score of genes, range shows moderate correlation among them.

To study feature importance, elbow method is used to find out number of clusters

<img width="314" alt="image" src="https://github.com/stutimishra7/Survival-Analysis/assets/104989737/78f9ea20-0ab2-40dc-b732-6354a32da957">

Fig2: Elbow curve showed k=2 to 4 as number of clusters.

**TSNE plots is being used to study high dimensional feature importance**

<img width="386" alt="image" src="https://github.com/stutimishra7/Survival-Analysis/assets/104989737/2a4ed168-a408-42d6-81e1-4d9d3f84e235">

Fig3: Visualization of clusters in 2-D space, features are moderately separated.

<img width="340" alt="image" src="https://github.com/stutimishra7/Survival-Analysis/assets/104989737/2178afa9-f268-43e2-b61b-d66d711253c1">

Fig4 : Visualization of clusters in 3-D space.

**Feature importance was also obtained with help of Random Forest**

<img width="133" alt="image" src="https://github.com/stutimishra7/Survival-Analysis/assets/104989737/0bce2008-86d8-4e83-bf96-9b672d940363">

Fig5: These are the values obtained after applying Random forest on clustered data

<img width="308" alt="image" src="https://github.com/stutimishra7/Survival-Analysis/assets/104989737/34543b55-edef-4929-8066-bcee88f78184">

Fig6:Bar chart showing the feature importance.

**To study significance of features, F-one way test was also performed**

<img width="310" alt="image" src="https://github.com/stutimishra7/Survival-Analysis/assets/104989737/21ac95e5-122e-4a18-9f97-ec5738c11a90">

Fig7: P-values are less than 0.05 that shows RWR scores of genes are quite significant 

**ROC-AUC analysis was also being done for RWR score on clustered data:**

Receiver Operating Characteristic (ROC) analysis and the calculation of the Area Under the Curve (AUC) are commonly used to evaluate the predictive performance of survival models, including those incorporating random walk scores. A higher AUC indicates better discriminatory power.


<img width="281" alt="image" src="https://github.com/stutimishra7/Survival-Analysis/assets/104989737/b75033f0-dd3e-4cb5-8e1d-aadeea2563fa">

Fig8: AUC obtained for TCGA-BRCA is moderate with RWR features.
