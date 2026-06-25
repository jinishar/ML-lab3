# **Lab Exercise 3 :** 

# **Student Survey: Simple Linear Regression using Scikit Learn, OLS, and Parameter Saving** 

## **Aim**

To collect real-world student survey data using Google Forms, preprocess
and clean the dataset, perform Simple Linear Regression using
Scikit-learn, manually compute the regression equation using Ordinary
Least Squares (OLS) formulas, compare both approaches, and save the
learned model parameters.

**Instructions**

1.  During the first 15 minutes of the lab session, fill out the Google
    Form shared, link :

> MCA-
> <https://docs.google.com/forms/d/e/1FAIpQLSf5FiV9cUhcPSVk3emXvAndNb7xCxNsAT4pN3noiIa0sc0qSA/viewform>

2.  Ensure that responses are collected from your classmates.

3.  Export the responses into CSV format.

4.  Use the collected dataset for all further analysis

Suggested dataset name:

student_survey.csv

**Problem Statement**

Using the dataset collected from the class survey form, perform Simple
Linear Regression analysis to determine whether:

1.  CIA percentage can predict GPA

2.  Attendance percentage can predict GPA

You are required to perform regression in two different ways:

1.  Using Scikit learn Linear Regression

2.  Manually using the mathematical equations of slope and intercept
    derived from Ordinary Least Squares (OLS)

Finally, compare the outputs obtained from both methods and save the
learned model parameters.

Refer this for getting and understanding :
[[https://colab.research.google.com/drive/1No\_\_uEMN0sq8y2oqGvRgL9FKMGAp7BxX#scrollTo=a7bfa6e8]{.underline}](https://colab.research.google.com/drive/1No__uEMN0sq8y2oqGvRgL9FKMGAp7BxX#scrollTo=a7bfa6e8)

**Tasks to Perform**

## **Part A: Data Collection and Preprocessing**

Perform the following steps:

1.  Load the dataset using Pandas

2.  Display the first 5 rows

3.  Check dataset dimensions

4.  Identify missing values

5.  Remove or handle null values

6.  Convert required columns into numerical datatype

7.  Remove duplicate records if present

8.  Generate statistical summary

9.  Select appropriate dependent and independent variables

# **Regression Experiments: Experiment 1**

Independent Variable (X):

CIA Percentage

Dependent Variable (Y):

GPA

## **Experiment 2**

Independent Variable (X):

Attendance Percentage

Dependent Variable (Y):

GPA

**Part B: Simple Linear Regression using Scikit-learn**

Perform the following:

1.  Split the dataset into training and testing sets

2.  Train the model using LinearRegression from Scikit learn

3.  Obtain:

    -   Slope

    -   Intercept

4.  Predict output values using the trained mod

**Part C: Manual Computation using Ordinary Least Squares (OLS)**

Using the same dataset, manually compute the regression line using the
OLS formulas given below.

Refer : ![](./image1.jpg){width="2.338542213473316in"
height="4.4113396762904635in"}**Manual Regression Equation**

Construct the regression equation manually using the computed slope and
intercept values.

**Comparison Task**

Compare the following:

1.  Predictions from Scikit learn

2.  Predictions from manually computed OLS equation

3.  Difference between both outputs

Provide observations regarding whether both methods produce similar
results.

# **Parameter Saving Task**

Save the parameters learned by the model using Pickle.

The following parameters must be saved:

1.  Slope

2.  Intercept

Suggested file name:

linear_regression_weights.pkl

Demonstrate:

1.  Saving parameters into Pickle file

2.  Loading the Pickle file

3.  Using loaded parameters for prediction

**Expected Output**

Submit the following:

1.  CSV dataset

2.  Data preprocessing notebook

3.  Scikit learn regression implementation

4.  Manual OLS calculation( self study )

5.  Comparison of both approaches

6.  Pickle file containing saved parameters

7.  Final observations and inference

Sample Viva Questions

1.  What is Simple Linear Regression?

2.  What is the role of slope and intercept?

3.  What is Ordinary Least Squares?

4.  Why do we square the errors in OLS?

5.  Difference between dependent and independent variable

6.  Why should data be cleaned before training?

7.  Why are slope and intercept called model parameters?

8.  Why do we save learned weights?

Note for your reference use these two-demo links: -

1.<https://colab.research.google.com/drive/1No__uEMN0sq8y2oqGvRgL9FKMGAp7BxX#scrollTo=a7bfa6e8>
