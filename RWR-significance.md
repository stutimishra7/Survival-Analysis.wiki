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

<img width="68" alt="image" src="https://github.com/stutimishra7/Survival-Analysis/assets/104989737/7b5049a1-9e67-4623-98a6-44a0a1036c5a">


<img width="301" alt="image" src="https://github.com/stutimishra7/Survival-Analysis/assets/104989737/804ce456-c6f0-4025-9444-1a87b77fe6ad">


<img width="66" alt="image" src="https://github.com/stutimishra7/Survival-Analysis/assets/104989737/3b05cc11-3884-4be1-af77-ca2e35b69a06">





<img width="281" alt="image" src="https://github.com/stutimishra7/Survival-Analysis/assets/104989737/b75033f0-dd3e-4cb5-8e1d-aadeea2563fa">















