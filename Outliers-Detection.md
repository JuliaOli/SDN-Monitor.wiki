## Outliers
In statistics, an outlier is a data point that differs significantly from other observations.An outlier may be due to variability in the measurement or it may indicate experimental error; the latter are sometimes excluded from the data set. An outlier can cause serious problems in statistical analyses.

Outliers can occur by chance in any distribution, but they often indicate either measurement error or that the population has a heavy-tailed distribution. In the former case one wishes to discard them or use statistics that are robust to outliers, while in the latter case they indicate that the distribution has high skewness (measure of the asymmetry of the probability distribution of a real-valued random variable about its mean) and that one should be very cautious in using tools or intuitions that assume a normal distribution. 

## Methods for handling outliers
### Linear Regression 
In statistics, linear regression is a linear approach to modeling the relationship between a scalar response (or dependent variable) and one or more explanatory variables (or independent variables). The case of one explanatory variable is called simple linear regression. For more than one explanatory variable, the process is called multiple linear regression.This term is distinct from multivariate linear regression, where multiple correlated dependent variables are predicted, rather than a single scalar variable.

Linear regression has many practical uses. Most applications fall into one of the following two broad categories:
- If the goal is prediction, or forecasting, or error reduction, linear regression can be used to fit a predictive model to an observed data set of values of the response and explanatory variables. After developing such a model, if additional values of the explanatory variables are collected without an accompanying response value, the fitted model can be used to make a prediction of the response.
- If the goal is to explain variation in the response variable that can be attributed to variation in the explanatory variables, linear regression analysis can be applied to quantify the strength of the relationship between the response and the explanatory variables, and in particular to determine whether some explanatory variables may have no linear relationship with the response at all, or to identify which subsets of explanatory variables may contain redundant information about the response.

### Nonlinear Regression
Nonlinear regression, like linear regression, assumes that the scatter of data around the ideal curve follows a Gaussian or normal distribution. This assumption leads to the familiar goal of regression: to minimize the sum of the squares of the vertical or Y-value distances between the points and the curve. Outliers can dominate the sum-of-the-squares calculation, and lead to misleading results. However, we know of no practical method for routinely identifying outliers when fitting curves with nonlinear regression.

## Our Model
In order to identify the outliers in the data provided by the traffic in the SDN based network, we use a polynomial regression to model the function that best represents the network and then we subtract the original curve with the obtained one, the result is our outliers. Knowing our outliers we can calculate the error, and then train a model that will predict the behavior of the network.

## References
- [Detecting outliers when fitting data with nonlinear regression – a new method based on robust nonlinear regression and the false discovery rate](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-7-123)
- [Robust regression and outlier detection for non-linear models using genetic algorithms](https://www.sciencedirect.com/science/article/pii/0169743995800417)
- [Outlier](https://en.wikipedia.org/wiki/Outlier)
- [Linear Regression](https://en.wikipedia.org/wiki/Linear_regression)