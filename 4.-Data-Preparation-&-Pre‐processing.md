**Data-Preparation for Random Walk Module**
 
1. First of all Protein-Gene mapping output file was being created with the help of script, protein network was obtained from string Db that was pre-processed for invalid gene names and other messy information to create the final gene-gene interaction file with score.
2. Merge all three csv in each data-set to prepare final data-set.
3. Grouping all the genes that are mutated corresponding to unique patient ids to form seed for the random walk code. 
4. Calculate unique mutation score (Sg values) with the help of following algorithm.

**Pseudo Algorithm:**
* For each x in gene list
   start
*  search x in mutated genes list[y], where y belongs list of unique patients
* if x is in mutated genes list[y]
* calculate length of mutated genes list[y]
* calculate sg score/length of mutated genes list[y]
   end
* Reiterate for another gene in list

5. List of genes mutated for each patient known as seed is obtained and unique mutation score list obtained for each mutated gene from the above algorithm are the two Inputs given to the Random walk module.

6. Once, Random walk is ran, Entire data matrix of unique RWR score for each patient and for each gene is created that is further used to create following matrices that also add up for Input:

Training Data matrix.
Test Data Matrix.
Validation Data Matrix
Clinical Information from the Data-set like Age, MSI, TMB.

**RWR matrix example:**

**Initialization of Matrix:** With the help of RWR code, Data-Matrix is created where:
Number of rows corresponds to numbers of patients in data-set.
Number of columns refers to the number of unique genes present in the cosmic data-base gene list.
![image](https://github.com/sakshig26/Survival-Analysis/assets/104989737/56059761-fcb1-41d7-a2be-ccd43f880119)

**Intermediate RWR O/P**
Once matrix is created, Random walk code is run to find out the unique score of each gene and the intermediate matrix is populated. This score tells about the relevance of the gene in the protein network given.
![image](https://github.com/sakshig26/Survival-Analysis/assets/104989737/5eaf0a05-5cc6-49b5-b291-bf5c9080b021)

**Final RWR matrix**
The matrix initialized at step 1 is now populated for each patient and each gene that is mutated as well as contained in the cosmic gene list and the final output looks like below where :
![image](https://github.com/sakshig26/Survival-Analysis/assets/104989737/797f4504-323b-475e-b092-04e06735e407)

7. The above file obtained contained few columns that completely turned to be blank that indicates the absence of the gene in the mutated gene list of the all the patient, hence completely drop-off.
8. For some of the columns, few matrix cells are blank that signifies that a corresponding gene is not mutated in a patient so it's RWR score is obtained by the average of the RWR score of the column.

9. Finally the above file is split into train, test, validation in the ration of 70%,20% and 10% and csv's are obtained.
10. To the above csv's, clinical information is appended. Records where either of Age, OS Months, OS status.MSI ,TMB is missing are dropped off.
 Below is the snippet for the same:

![image](https://github.com/sakshig26/Survival-Analysis/assets/104989737/67a88bbb-fc5d-4178-a199-e77a07b7ea5e)

11.These files are fed into the proposed model and prognostic Index file is obtained that is given to the Survival analysis module for studying survivability.
![image](https://github.com/sakshig26/Survival-Analysis/assets/104989737/2d05cad7-3dee-4c35-8543-c6cd85e25201)












