We chose to implement the following interactive visualization techniques: slider to filter data ranges, dropdowns to select columns for x/y axes, button to switch x and y axes, tooltip to show data details, and dropdown to select variable for color encoding. These were our initial choices, which we expanded upon as we developed our project. 

Our data domain was the Boston housing dataset, commonly used for data science algorithms. This dataset contains information collected by the U.S Census Service concerning housing in the area of Boston Massachusetts. It was obtained from [this github page](https://github.com/selva86/datasets/blob/master/BostonHousing.csv), and has been used extensively throughout the literature to benchmark algorithms. 

There are 14 attributes in each case of the dataset:

CRIM - per capita crime rate by town

ZN - proportion of residential land zoned for lots over 25,000 sq.ft.

INDUS - proportion of non-retail business acres per town.

CHAS - Charles River dummy variable (1 if tract bounds river; 0 otherwise)

NOX - nitric oxides concentration (parts per 10 million)

RM - average number of rooms per dwelling

AGE - proportion of owner-occupied units built prior to 1940

DIS - weighted distances to five Boston employment centres

RAD - index of accessibility to radial highways

TAX - full-value property-tax rate per $10,000

PTRATIO - pupil-teacher ratio by town

B - 1000(Bk - 0.63)^2 where Bk is the proportion of blacks by town

LSTAT - % lower status of the population

MEDV - Median value of owner-occupied homes in $1000's

With this dataset we wanted users to be able to explore these variables and how they may relate to one another. Plotting chosen variables against each other on a scatter plot easily demonstrates patterns and trends in the data, particularly in providing insights to correlations/effects between two variables. The ability to choose another variable for color encoding adds complexity to the visualization, and allows for three variables to be compared at once. The filtering and tooltip option allows for more detailed and customized interaction. Overall, these functionalities were included to help users quickly evaluate the variables in their data, and lead them to deeper analysis and areas of exploration. Ultimately, we wanted to create a visualization tool that facilitated exploratory analysis for complex and multivariate datasets. 

Storyboards:

![](http://i66.tinypic.com/33xyb1y.jpg)
![](http://i65.tinypic.com/29bmuyo.jpg)
![](http://i63.tinypic.com/x0xwtt.jpg)
![](http://i67.tinypic.com/6htaf8.jpg)
![](http://i66.tinypic.com/qoatcy.jpg)
![](http://i64.tinypic.com/n3q07m.jpg)
![](http://i67.tinypic.com/covte.jpg)