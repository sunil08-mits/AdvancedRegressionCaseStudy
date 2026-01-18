# Project Name
> build a model for predict the price of houses with the available independent variables. Determine the optimal value of lambda for ridge and lasso regression.


## Table of Contents
* [General Info](#general-information)
* [Technologies Used](#technologies-used)
* [Conclusions](#conclusions)
* [Acknowledgements](#acknowledgements)

<!-- You can include any other section that is pertinent to your problem -->

## General Information
- Problem Statement: A US-based housing company named Surprise Housing has decided to enter the Australian market. The company uses data analytics to purchase houses at a price below their actual values and flip them on at a higher price. For the same purpose, the company has collected a data set from the sale of houses in Australia. The data is provided in the CSV file below.

- Busienss Goal:You are required to model the price of houses with the available independent variables. This model will then be used by the management to understand how exactly the prices vary with the variables. They can accordingly manipulate the strategy of the firm and concentrate on areas that will yield high returns. Further, the model will be a good way for management to understand the pricing dynamics of a new market.

<!-- You don't have to answer all the questions - just the ones relevant to your project. -->

## Conclusions
- Conclusion 1: There were mnay predictors was part of data set. Following steps foollowed to build model: Analysis, Cleaning, Visulaization, Preparation inclduing scaling, then create model and in last apply regularization.
- Conclusion 2: Dummy variables created and Heatmap used to see the multicollinearity. Some of the correlated variables are removed using corelated index of the common variables. 
- Conclusion 3: VIF and RFE & Manual elimination technique used to remove unwanted and multicorrelated predictors. 
- Conclusion 4: Since non-linearity was found in data. Hence, regularization technique Ridge and Lasso applied.
- Conclusion 5: Lasso did slightly better job than ridge technique. All preditors co-efficients also determined via model.
- Conclusion 6: Overfitting was removed from model and got better R2 value on train and test data both. 

## Technologies Used

- library - Numpy, Pandas, math, Sklearn.feature_selection, sklearn.linear_model, statsmodels, seaborn, sklearn.metrics, sklearn.model_selection, linear_model

## Acknowledgements
Give credit here.
- This project was inspired by upGrad Learning platform as an case study to build a Advanced Linear Regression model to predict the price of a house
- References if any...
- This project was based on [this tutorial](https://learn.upgrad.com/course/9258/segment/62983/383447/1155604/5764844).


## Contact
Created by [@sunil08-mits] - feel free to contact me! Name - Sunil Sharma


<!-- Optional -->
<!-- ## License -->
<!-- This project is open source and available under the [... License](). -->

<!-- You don't have to include all sections - just the one's relevant to your project -->