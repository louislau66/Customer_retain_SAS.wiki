# I. Background and Objective

## I.I Background:
Wireless company provided two years of sales data to analysis customers behavior and segmentations to develop strategies to maximize profit while retaining the valuable customers. 
## I.II Objective:
Analyze customer by status, tenure, credit, province and all other factors to gain useful information. 
Provide data to management team to help develop future strategies. 

# II Explore the customers data 
General overview of dataset: # of observations (102255). All variables (10 in total) list and their attributes. Printout of first 2 observations to check if all data have been properly imported. 

![](https://github.com/louislau66/Customer_retain_SAS/blob/master/image/Picture1.png)
![](https://github.com/louislau66/Customer_retain_SAS/blob/master/image/Picture2.png)

# III. Data Preparation
Analyze the missing values for all character & numeric variables. The missing value for sales are replaced with mean of sales (181.25) to obtain a better overview of sales data. The missing values for other variables (Age, province…etc.) are ignored to avoid statistical bias.  To check & confirm if any redundant entry for account number (Acctno). 

![](https://github.com/louislau66/Customer_retain_SAS/blob/master/image/Picture3.png)

# IV. Information of Deactivated and Active accounts
There are 19635 deactivated accounts in the list with the earliest deactivation on 01/25/1999 and the latest deactivation on 01/20/2001. There are 82620 active accounts in the list with the earliest activation on 01/20/1999 and the latest activation on 01/20/2001. 

![](https://github.com/louislau66/Customer_retain_SAS/blob/master/image/Picture4.png)
![](https://github.com/louislau66/Customer_retain_SAS/blob/master/image/Picture5.png)

# V. Age and province distributions of active and deactivated customers
From the table, we observe the following facts:
* The province of ON has higher percentage of active accounts (44.03%) then any other province. Followed by BC (22.94%), NS(12%), AB(10.66%) and QC(10.37%). We notice the same trend for deactivated accounts- ON(44.06%), BC(22.94%), NS(11.91%),   AB(10.77%) then QC(10.32%).
* The age segment of 41-60 yrs has higher number of accounts (39.61%) than any other age segments. Followed by 21-40 yrs (27.69%), 60 and above (24.83%) and age below 20 yrs old(7.87%).

![](https://github.com/louislau66/Customer_retain_SAS/blob/master/image/Picture100.png)

# VI. Age and province distributions of active and deactivated customers 
We further divided accounts into 4 categories based on the sales amount (< $100, $100---500, $500-$800, $800 and above ).   We observe the following facts:
* For most age and province groups, less than 10% accounts have sales higher than 00.
* For all age and province groups, accounts have less than 00 sale represent roughly 50% of total number of accounts of that segment. 
There’s a big room for improvement by increasing the sale of those low sale accounts. 

![](https://github.com/louislau66/Customer_retain_SAS/blob/master/image/Picture6.png)
![](https://github.com/louislau66/Customer_retain_SAS/blob/master/image/Picture7.png)

# VII. Tenure day analysis
I used 08 Feb, 2001 as ‘Today’ to calculate the tenure. To allow some accounts fall into Tenure<30 days category.  
* For active account, tenure is calculated as today()-Activation date.
* For deactivated account, tenure is calculated as Deactivation date – Activation date.
The average tenure day for all account is 298 days with a large deviation of 198. If we do a break down on account status (Active, Deactivated), we can see tenure day distribution as right diagram. 

![](https://github.com/louislau66/Customer_retain_SAS/blob/master/image/Picture8.png)
![](https://github.com/louislau66/Customer_retain_SAS/blob/master/image/Picture9.png)

# VIII. Association between the tenure segments and 'Good Credit’, 'Rate Plan ' and 'Dealer Type' 
* For all tenure segments, Dealer type A1 have higher number of accounts. Followed by dealer type B1, C1 and A2.
* For all tenure segments, the number of good credit accounts are higher than the number of bad credit accounts. 
![](https://github.com/louislau66/Customer_retain_SAS/blob/master/image/Picture101.png)
![](https://github.com/louislau66/Customer_retain_SAS/blob/master/image/Picture102.png)

# IX. Association between Account status and Dealer type
Deactivation rate (Deactivated account / total account by dealer type) for  A2 is higher than the other dealers type (A1:18.94%  A2: 22.64% B1:18.77%  C1:18.14% ). Further investigation is required to find the root cause (Insufficient staff? Require additional training? ..etc.)

![](https://github.com/louislau66/Customer_retain_SAS/blob/master/image/Picture10.png)

# X. Account Status & Tenure 
We perceive 87.23% of active accounts and 77.85% deactivated accounts fall into 61-one year and Over one year segments. We could further divide these two segments to gain more accurate distribution. 

![](https://github.com/louislau66/Customer_retain_SAS/blob/master/image/Picture11.png)

# XI. Account Status with new Tenure segment 
After re-segment one year period with a 60 days span, we notice there is a high rate of deactivation during the first 60 days. Then the deactivation rate gradually decrease as time passed. The longer customers stay with us, the less likely they will deactivate. 

![](https://github.com/louislau66/Customer_retain_SAS/blob/master/image/Picture12.png)

# XII. Account analysis among account status, credit status and age segments
* Bad credit customers have much higher deactivation rate than good credit customers (27.71% vs. 15.48%).
* Customers with good credit contribute more than double profit than customers with bad credit (1,886,063.75 vs. ,244,200.75).

![](https://github.com/louislau66/Customer_retain_SAS/blob/master/image/Picture13.png)
![](https://github.com/louislau66/Customer_retain_SAS/blob/master/image/Picture14.png)

# XIII. Variables Correlation & Coefficient study
The purpose of correlation coefficient study is to find if we can build model to make  prediction. 
The following conversions have been made prior the correlation coefficient study:
* Acctype (‘Active’=1 ‘Deactive’=0)
* Dealertype (‘A2’=1 ‘C1’=2 ‘B1’=3 ‘A1’=4) /ascending by account numbers.
From the table below, we can only observe week association between Acctype and Goodcredit. The other pairs have no significant associations.

![](https://github.com/louislau66/Customer_retain_SAS/blob/master/image/Picture15.png)

# Summary
* The province of ON has higher percentage of active accounts (44.03%) then any other province. Followed by BC (22.94%), NS(12.%), AB(10.66%) and QC(10.37%). We notice the same trend for deactivated accounts- ON(44.06%), BC(22.94%), NS(11.91%),   AB(10.77%) then QC(10.32%).
* The age segment of 41-60 yrs has higher percentage of total account (39.61%) than any other age segments. Followed by 21-40 yrs (27.69%), 60 and above (24.83%) and age below 20 yrs old(7.87%) age segment. 
* We observe higher rate of deactivations and activations in the month of December comparing with any other months. We need to continue attacking new customers while retaining the old customers.  
* Deactivated accounts contribute only 20% of total sale amount. And active accounts contribute 80% of total sale amount. 
* Bad credit customers have much higher deactivation rate then good credit customers. (27.71% vs. 15.48%). Also bad credit customers have less than 50% sale amount comparing with good credit customers (,244,200.75  vs. 1,886,063.75).
* Dealer type A1 have higher number of accounts. Followed by dealer type B1, C1 and A2.  Dealer A2 deactivation rate is higher than the other dealers. Further investigation required to find the root cause.
* For most age and province groups, less than 10% of accounts have sales higher than 00. Accounts with sale less than 00 represent roughly 50% of total accounts. We need develop strategies for increasing sale for those low sale accounts. 
* The longer customers stay with us, the less likely they deactivate their accounts . 
