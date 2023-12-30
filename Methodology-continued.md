In this work, the whole methodology is divided into three major modules:

1. Random walk module
2. Deep Neural Network module
3. Survival Analysis Module

![proposed](https://github.com/sakshig26/Survival-Analysis/assets/104989737/a72d0271-2520-4475-b95b-fe4fdad047e5)

Fig: Overview of proposed Methodology

**Step 1:** TCGA-cancer Data is downloaded and processed from the https://www.cbioportal.org/. Relevant files (sample, mutation and clinical) were merged and requirement specific data-set was being formed.

**Step 2:** Exploratory data-analysis is being done on the merged data and graphs are being drawn to study information like gender, staging information, missing values, statistics of data etc.

**Step 3:** In this step, seed for Random walk module is being formed by finding out mutated genes for each unique patient. This list look below where P1, P2, P3 signifies patient id and other columns specifies genes mutated from TCGA-Data:

<img width="527" alt="image" src="https://github.com/sakshig26/Survival-Analysis/assets/104989737/572f68b1-f646-4cbe-b025-50d9a02e4bb4">

**Step 4: Random Walk Module**

This step is very important and novel part of the proposed methodology. In the proposed methodology, Random walk module takes "mutated genes list" for each patient and runs the Random walk on the regulatory gene network from string data-base and gives the relevance score of each gene with respect to the seed that is an intermediate output and looks like this:

<img width="160" alt="image" src="https://github.com/sakshig26/Survival-Analysis/assets/104989737/883aaf46-f064-4090-8e38-101d085d5dc7">

Fig: Snippet of intermediate output obtained

Once Random walk is run for seeds, entire matrix of unique Random walk score for each gene present in the mutated gene list and for each patient is obtained that has:

**Number of rows**: number of unique patients

**Number of columns**: number of genes present in the Cosmic data-base genes list.

<img width="583" alt="image" src="https://github.com/sakshig26/Survival-Analysis/assets/104989737/f73e61a3-1669-476d-823f-1ee934c42af9">

Fig: Unique RWR score matrix of genes

This matrix is further split into train, test and validation to prepare module for next module.

**Step 5:** Data Preparation for Deep Neural Network module

To the matrices obtained above, some piece of information is appended so that it can be fed into the proposed architecture. The information include:
1. Overall Survival Months
2. Overall Survival Status
3. Age
4. TMB-Tumor Mutation Burden
5. MSI Sensor Score

This additional information is quite beneficial for Cox-PH model for finding out prognostic Index.

This statistical method is employed to examine the correlation between an individual's survival time and one or more predictor variables when the proportional hazards assumption is true, the Cox Proportional-Hazards model is especially helpful because it does not make any assumptions about the survival time distribution. The Cox model makes the assumption that the hazard ratios between any two people remain constant across time, and the hazard function depicts the instantaneous failure rate at any given time. The output of this module is prognostic Index that act as input to the last model that is survival analysis.

**Prognostic Index**
A prognosis index, which can also be used to assess the risk or probability of a specific result, is a numerical summary of data from numerous prognostic factors. It is sometimes referred to as a prognostic score or prognostic model. Prognostic factors are characteristics linked to the probability of a particular event or result, like the recurrence, progression, or survival of a disease.

**Step 6:** Survival Analysis Model

The Kaplan-Meier estimator is a non-parametric technique for estimating the survival function. The prognostic Index obtained from above is given to Kaplan-Meier along with time-to-event data and event type to find overall survivability of the patients. Based on threshold set for median value of PI, two groups are formed for the patients: one below and one above threshold and survival curves are obtained and p-value that signifies survival probabilities are also obtained.

![Screenshot 2023-07-31 211834](https://github.com/sakshig26/Survival-Analysis/assets/104989737/12c31e10-d93b-4cb9-a36e-30ead095f9f1)

Fig: An example of Survival curve obtained for two group of patients
 