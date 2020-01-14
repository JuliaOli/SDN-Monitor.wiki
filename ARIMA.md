# ARIMA: AutoRegressive Integrated Moving Average
A popular and widely used statistical method for time series forecasting is the ARIMA model. ARIMA is an acronym that stands for AutoRegressive Integrated Moving Average. It is a class of model that captures a suite of different standard temporal structures in time series data.

This acronym is descriptive, capturing the key aspects of the model itself. Briefly, they are:
* **AR:** Autoregression. A model that uses the dependent relationship between an observation and some number of lagged observations.
* **I:** Integrated. The use of differencing of raw observations (e.g. subtracting an observation from an observation at the previous time step) in order to make the time series stationary.
* **MA:** Moving Average. A model that uses the dependency between an observation and a residual error from a moving average model applied to lagged observations.

Each of the components are explicitly specified in the model as a parameter. A standard notation is used of ARIMA(p,d,q) where the parameters are substituted with integer values to quickly indicate the specific ARIMA model being used.

## Parameters

The parameters of the ARIMA model are defined as follows:

* **p:** The number of lag observations included in the model, also called the lag order (the lag length is how many terms back down the AR process you want to test for serial correlation).
* **d:** The number of times that the raw observations are differenced, also called the degree of differencing.
* **q:** The size of the moving average window, also called the order of moving average.

A value of 0 can be used for a parameter, which indicates to not use that element of the model. 


## Code time

Below is an example of loading the Shampoo Sales dataset with Pandas with a custom function to parse the date-time field. The dataset is baselined in an arbitrary year, in this case 1900. If the time series is not stationary it will require differencing to make it stationary, at least a difference order of 1. Stationary time series is when the mean and variance are constant over time. It is easier to predict when the series is stationary. 
Taking a quick look at an autocorrelation plot of the time series, the example below plots the autocorrelation for a large number of lags in the time series.

``` python
from pandas import read_csv
from pandas import datetime
from matplotlib import pyplot
 
def parser(x):
	return datetime.strptime('190'+x, '%Y-%m')
 
series = read_csv('shampoo-sales.csv', header=0, parse_dates=[0], index_col=0, squeeze=True, date_parser=parser)
print(series.head())
autocorrelation_plot(series)
pyplot.show()
```
The data is also plotted as a time series with the month along the x-axis and sales figures on the y-axis. Running the example, we can see that there is a positive correlation with the first 10-to-12 lags that is perhaps significant for the first 5 lags. A good starting point for the AR parameter of the model may be 5, which we can obtain with the autocorrelation function. 

# ARIMA: Python

* **Step 1 — Check stationarity:** If a time series has a trend or seasonality component, it must be made stationary before we can use ARIMA to forecast. .
* **Step 2 — Difference:** If the time series is not stationary, it needs to be stationarized through differencing. Take the first difference, then check for stationarity. Take as many differences as it takes. Make sure you check seasonal differencing as well.
* **Step 3 — Filter out a validation sample:** This will be used to validate how accurate our model is. Use train test validation split to achieve this
* **Step 4 — Select AR and MA terms:** Use the ACF and PACF to decide whether to include an AR term(s), MA term(s), or both.
* **Step 5 — Build the model:** Build the model and set the number of periods to forecast to N (depends on your needs).
* **Step 6 — Validate model:** Compare the predicted values to the actuals in the validation sample.

The statsmodels library provides the capability to fit an ARIMA model.

An ARIMA model can be created using the statsmodels library as follows:

* Define the model by calling ARIMA() and passing in the p, d, and q parameters.
* The model is prepared on the training data by calling the fit() function.
* Predictions can be made by calling the predict() function and specifying the index of the time or times to be predicted.

First, we fit an ARIMA(5,1,0) model. This sets the lag value to 5 for autoregression, uses a difference order of 1 to make the time series stationary, and uses a moving average model of 0.

``` python
from pandas import read_csv
from pandas import datetime
from matplotlib import pyplot
 
from pandas import DataFrame
from statsmodels.tsa.arima_model import ARIMA
from matplotlib import pyplot
 
def parser(x):
	return datetime.strptime('190'+x, '%Y-%m')
 
series = read_csv('shampoo-sales.csv', header=0, parse_dates=[0], index_col=0, squeeze=True, date_parser=parser)
# fit model
model = ARIMA(series, order=(5,1,0))
model_fit = model.fit(disp=0)
print(model_fit.summary())

# plot residual errors
residuals = DataFrame(model_fit.resid)
residuals.plot()
pyplot.show()
residuals.plot(kind='kde')
pyplot.show()
print(residuals.describe())
```
Residuals of an observed value is the difference between the observed value and the estimated value of the quantity of interest (for example, a sample mean).

## ARIMA MODEL: FORCAST

We can use the predict() function on the [ARIMAResults](http://www.statsmodels.org/devel/generated/statsmodels.tsa.arima_model.ARIMAResults.html) object to make predictions. It accepts the index of the time steps to make predictions as arguments. These indexes are relative to the start of the training dataset used to make predictions.

If we used 100 observations in the training dataset to fit the model, then the index of the next time step for making a prediction would be specified to the prediction function as start=101, end=101. This would return an array with one element containing the prediction.

We also would prefer the forecasted values to be in the original scale, in case we performed any differencing (d>0 when configuring the model). This can be specified by setting the typ argument to the value ‘levels’: typ=’levels’.

Alternately, we can avoid all of these specifications by using the forecast() function, which performs a one-step forecast using the model.

**A rolling forecast is required given the dependence on observations in prior time steps for differencing and the AR model.** A crude way to perform this rolling forecast is to re-create the ARIMA model after each new observation is received.

```python
from pandas import read_csv
from pandas import datetime
from matplotlib import pyplot
from statsmodels.tsa.arima_model import ARIMA
from sklearn.metrics import mean_squared_error
 
def parser(x):
	return datetime.strptime('190'+x, '%Y-%m')
 
series = read_csv('shampoo-sales.csv', header=0, parse_dates=[0], index_col=0, squeeze=True, date_parser=parser)
X = series.values
size = int(len(X) * 0.66)
train, test = X[0:size], X[size:len(X)]
history = [x for x in train]
predictions = list()
for t in range(len(test)):
	model = ARIMA(history, order=(5,1,0))
	model_fit = model.fit(disp=0)
	output = model_fit.forecast()
	yhat = output[0]
	predictions.append(yhat)
	obs = test[t]
	history.append(obs)
	print('predicted=%f, expected=%f' % (yhat, obs))
error = mean_squared_error(test, predictions)
print('Test MSE: %.3f' % error)
# plot
pyplot.plot(test)
pyplot.plot(predictions, color='red')
pyplot.show()
```

## Configuring an ARIMA Model

The classical approach for fitting an ARIMA model is to follow the **Box-Jenkins Methodology**.This is a process that uses time series analysis and diagnostics to discover good parameters for the ARIMA model.

In summary, the steps of this process are as follows:

* **Model Identification:** Use plots and summary statistics to identify trends, seasonality, and autoregression elements to get an idea of the amount of differencing and the size of the lag that will be required.
* **Parameter Estimation:** Use a fitting procedure to find the coefficients of the regression model.
* **Model Checking:** Use plots and statistical tests of the residual errors to determine the amount and type of temporal structure not captured by the model.

The process is repeated until either a desirable level of fit is achieved on the in-sample or out-of-sample observations (e.g. training or test datasets). Given that the model can be fit efficiently on modest-sized time series datasets, **grid searching parameters** of the model can be a valuable approach. Another method to estimate out-of-sample prediction error and thereby relative quality of statistical models for a given set of data is **Akaike information criterion (AIC)**.

## References
* [Time series Forecasting: ARIMA models](https://towardsdatascience.com/time-series-forecasting-arima-models-7f221e9eee06)
* [How to Create an ARIMA Model for Time Series Forecasting in Python](https://machinelearningmastery.com/arima-for-time-series-forecasting-with-python/)
* [Time series forecasting using a hybrid ARIMA and neural network model](https://www.sciencedirect.com/science/article/pii/S0925231201007020)
* [Significance of ACF and PACF Plots In Time Series Analysis](https://towardsdatascience.com/significance-of-acf-and-pacf-plots-in-time-series-analysis-2fa11a5d10a8)
* [Prediction-Based Switch Migration Scheduling for SDN Load Balancing](https://ieeexplore.ieee.org/abstract/document/8761469#deqn1)




