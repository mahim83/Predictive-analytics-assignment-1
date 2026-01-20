LEARNING PROBABILITY DENSITY FUNCTION USING NON-LINEAR TRANSFORMATION

PROBLEM STATEMENT

The objective of this project is to learn a probability density function from air quality data using a roll-number-based non-linear transformation. The NO₂ pollutant values are transformed and then modeled using a Gaussian-type probability density function.

TASKS PERFORMED

STEP 1: DATA TRANSFORMATION

Each value of x is transformed into z using the function:
z = x + a_r * sin(b_r * x)

where:
a_r = 0.05 * (r mod 7)
b_r = 0.3 * (r mod 5 + 1)
Here, r represents the university roll number.

STEP 2: LEARNING THE PROBABILITY DENSITY FUNCTION

After transformation, the values of z are modeled using:
p̂(z) = c * exp( −λ (z − μ)² )
The parameters μ, λ, and c are learned using Maximum Likelihood Estimation assuming a Gaussian-like distribution.


DATASET USED

Source: India Air Quality Dataset (Kaggle)

Feature used: NO2

File used: data.csv

Only valid numeric NO₂ values are considered.

METHODOLOGY

The NO₂ values are extracted from the dataset and cleaned by removing missing and non-numeric entries. These values are treated as the input variable x. A roll-number-based non-linear transformation is applied to obtain the transformed variable z.
A Gaussian-type probability density function is then assumed. The mean of the transformed data is taken as μ. The variance is computed using mean squared deviation, which is used to calculate λ. The constant c is derived to normalize the probability density function.

RESULTS

The learned parameters obtained from the dataset are:

mu = 25.80852810507795

lambda = 0.0014602981943535847

c = 0.021559855102460328

TOOLS AND LIBRARIES

Python

NumPy

Pandas

AUTHOR

Mahim Katiyar

Computer Engineering

Thapar Institute of Engineering and Technology, Patiala
