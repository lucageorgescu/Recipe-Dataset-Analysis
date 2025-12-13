# Analyzing the connection between Recipe Duration and Calorie Count
By: luca Georgescu

This repository consists of my Final Project for DSC 80 at UCSD

## Introduction

Food and nutrition data play a very important role in helping individuals make informed dietary decisions. An important factor in dietary decisions is a recipe's cooking time. Everybody has different responsibilities that take up their time, so sometimes it can be difficult to choose between efficiency and health.
The central question of this project is: **How does the duration of a recipe affect its calorie count?** 
This question is particularly important because individuals need to know if there is a health benefit to spending that extra time cooking instead of handling their other responsibilities.

So, in order to answer this question, I analyzed two relevant datasets.

The first dataset, *recipes*, has 83782 rows and 12 columns.
Its columns are the following:

| Column Name | Column Description |
|------------|-------------------|
| name | Name of the recipe |
| id | Unique identifier for the recipe |
| minutes | Recipe Cooking Duration (in minutes) |
| contributor_id | Unique identifier of the user who submitted the recipe |
| submitted | Date the recipe was submitted |
| tags | List of categorical tags describing the recipe |
| nutrition | List of nutritional values for the recipe (e.g., calories, fat, sugar, sodium, protein) |
| n_steps | Number of preparation steps in the recipe |
| steps | List of textual instructions describing how to prepare the recipe |
| description | Short textual description of the recipe provided by the contributor |
| ingredients | List of ingredients used in the recipe |
| n_ingredients | Total number of ingredients used in the recipe |

The second dataset, *interactions*, has 731927 rows and 5 columns.
Its columns are the following:

| Column Name | Column Description |
|------------|-------------------|
| user_id | ID of the user submitting the rating/review |
| recipe_id | ID of the recipe the user is rating |
| date | Date which the user submitted the rating |
| rating | Discrete rating which the user gave the recipe from 1-5 |
| review | Textual review of the recipe given by the user |

## Data Cleaning and Exploratory Data Analysis

In order to conduct my analysis, I combined the two datasets into one clean dataframe.

### Data Merging/Cleaning Steps

* Calculate the average rating per recipe
    * I left merged the recipes and interactions datasets in order to match the ratings with their respective recipes
    * Then I filled all ratings of 0 with np.nan since ratings should be on a 1-5 scale
    * Finally I calculated the average rating for each recipe and left merged it into the original ratings recipe
    * Note: The rest of the project will focus on the recipes dataset with the added average rating per recipe since the rest of the columns in the interactions dataset are of no use for my analysis
* Split value in nutrition column into seperate columns
    * Since I am interested in the specific nutritional values of each recipe, it is useful to look at each nutritional value independently
* Drop id, contributor_id, submitted, steps, description, ingredients, and tags columns from dataset
    * These columns are not useful for my analysis so I will drop them from the dataset
* Remove recipes with outliers in their calories or minutes columns
    * There are some recipes with incredibly large calorie counts or recipe durations, so using the IQR method, I identified these outliers and removed them from the dataset so that they do not skew our future analysis
* Create column including rounded average ratings
    * Rounding the average_rating column to 1, 2, 3, 4, or 5 will be useful in my analysis later
* Create binary column, *60_min_or_less*, which identifies if a recipe's duration is less than or equal to 60 minutes or longer
    * This is a good way to differentiate between recipes with "short" and "long" cooking times

After performing these data cleaning steps, we are left with a dataset relevant to our analysis. It has 71475 rows and 14 columns.

The first 5 rows of the dataset are:

| name                                 |   minutes |   n_steps |   n_ingredients |   average_rating |   calories |   total_fat |   sugar |   sodium |   protein |   saturated_fat |   carbohydrates |   rounded_average_rating | 60_min_or_less   |
|:-------------------------------------|----------:|----------:|----------------:|-----------------:|-----------:|------------:|--------:|---------:|----------:|----------------:|----------------:|-------------------------:|:-----------------|
| 1 brownies in the world    best ever |        40 |        10 |               9 |                4 |      138.4 |          10 |      50 |        3 |         3 |              19 |               6 |                        4 | True             |
| 1 in canada chocolate chip cookies   |        45 |        12 |              11 |                5 |      595.1 |          46 |     211 |       22 |        13 |              51 |              26 |                        5 | True             |
| 412 broccoli casserole               |        40 |         6 |               9 |                5 |      194.8 |          20 |       6 |       32 |        22 |              36 |               3 |                        5 | True             |
| millionaire pound cake               |       120 |         7 |               7 |                5 |      878.3 |          63 |     326 |       13 |        20 |             123 |              39 |                        5 | False            |
| 2000 meatloaf                        |        90 |        17 |              13 |                5 |      267   |          30 |      12 |       12 |        29 |              48 |               2 |                        5 | False            |

### Univariate Analysis

<iframe
  src="assets/recipe_duration_histo.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

The graph above shows the distribution of calorie counts throughout our cleaned dataset. We can see that the calorie counts are skewed right, which means that a majority of the recipes have lower calorie counts while there are some recipes which have relatively high calorie counts.

### Bivariate Analysis

<iframe
  src="assets/recipe_duration_calorie_boxplot.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

The graph above shows the distribution of calorie counts for recipes with cooking times less than or equal to 60 minutes and recipes with cooking times greater than 60 minutes using boxplots. From this analysis, we can see that recipes with longer cooking times tend to have more calories than recipes with shorter cooking times.

### Interesting Aggregates

|   rounded_average_rating |   False |    True |
|-------------------------:|--------:|--------:|
|                        1 | 358.972 | 281.04  |
|                        2 | 371.548 | 305.696 |
|                        3 | 384.832 | 317.335 |
|                        4 | 389.395 | 316.081 |
|                        5 | 386.66  | 307.93  |

The pivot table above shows that average calorie count for each combination of groups of rounded average rating and 60 min or less. We can see that there is a slight correlation between higher rounded average ratings and higher caloried counts. We can also see that recipes with cooking times less than or equal to 60 minutes (True in the table column) tend to have lower calorie counts than recipes with longer cooking times (True).

This pivot table, along with our bivariate analysis, shows that there might be a trend between recipe cooking time and recipe calorie count.

## Assessment of Missingness

## NMAR Analysis

There doesn't seem to be any columns which are NMAR in our cleaned dataset, but the I believe the *description* column in our original merged dataset is NMAR.

I believe that the *description* column is NMAR because adding a description to your recipe is optional, so contributors which do not feel strongly about their recipe due to it being unoriginal or some other factor may not be motivated enough to provide a description. On the other hand, contributors which believe their recipe is very good and really want to share it with others may feel more inclined to add a description. Since these factors are not disclosed in the dataset, I conclude that the *description* column is NMAR.

To explain the missingness better, it may be beneficial to obtain a contributor's rating of their own recipe to see if there is a correlation between low contributor recipe ratings and description missingness.

## Missingness Dependency

Another column which has significant missingness is the *average_rating* column. This is due to the original ratings of 0 which were replaced with np.nan.

To assess the missingness dependency of *average_rating*, I will investigate if the missingness depends on the *n_ingredients* column or the *calories* column.

### n_ingredients

**Null Hypothesis**: The missingness of *average_rating* does not depend on *n_ingredients*

**Alternate Hypothesis**: The missingness of *average_rating* depends on *n_ingredients*

***Test Statistic***: Absolute difference in mean n_ingredients between recipes with null_average_rating and recipes with non-null average_rating

***Significance Level***: 0.05

I ran a permutation test which shuffled the *average_rating* column's missingness 1000 times in order to simulate 1000 test statistics.

The distribution of the simulated test statistics relative to the observed statistic is below:

<iframe
  src="assets/missingness_n_ingredients_histo.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

The observed statistic of **0.16** leads to a p-value of **0.057**. Since our p-value is greater than our significance level **0.057 > 0.05**, we fail to reject the null hypothesis and can not conclude that the missingness of *average_rating* depends on *n_ingredients*.

### calories

**Null Hypothesis**: The missingness of *average_rating* does not depend on *calories*

**Alternate Hypothesis**: The missingness of *average_rating* depends on *calories*

**Test Statistic**: Absolute difference in mean calories between recipes with null_average_rating and recipes with non-null average_rating

**Significance Level**: 0.05

Again, I ran a permutation test which shuffled the *average_rating* column's missingness 1000 times in order to simulate 1000 test statistics.

The distribution of the simulated test statistics relative to the observed statistic is below:

<iframe
  src="assets/missingness_calories_histo.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

The observed statistic of **10.53** leads to a p-value of **0.021**. Since our p-value is less than our significance level **0.021 < 0.05**, we reject the null hypothesis and conclude that our observed statistic is statistically significant. So there is evidence that the missingness of *average_rating* depends on *calories*.

## Hypothesis Testing

Next, I will perform a permutation test in order to analyze if the distribution of calorie counts of recipes which take less than or equal to 60 minutes is the same as the distributino of calorie counts of recipes which take longer than 60 minutes. This is a continuation of my bivariate analysis using statistical inference.

**Null Hypothesis**: Recipes that take less than or equal to 60 minutes have the same amount of alories as recipes that take longer than 60 minutes.

**Alternate Hypothesis**: Recipes that take less than or equal to 60 minutes have less calories than recipes that take longer than 60 minutes.

**Test Statistic**: Difference in calorie means between recipes that take less than or equal to 60 minutes and recipes that take longer

**Significance Level**: 0.05

I chose to run a permutation test because I have no information on the overall population of recipes. By running a permutation test I can test if the two distributions come from the same population. I proposed that the mean calorie count for shorter recipes is less than the mean calorie count for longer recipes because this is the trend I have seen throughout my bivariate analysis. I also chose the threshold between "long" and "short" recipes has 60 minutes because I already have this data in the *60_min_or_less* column of the cleaned dataset. This test will ultimately provide statistical evidence on whether there is a relationship between cooking time and calorie count.

To perform this permutation test, I shuffled the *60_min_or_less* column 5000 times in order to obtain 5000 independent test statistics.

**Conclusion**: The observed statistic of **-77.04** give a p-value of **0.0** relative to the 5000 simulated test statistics. Sine the p-value is less than the significance level (0.0 < 0.05), I can reject the null hypothesis. This means that there is statistical evidence that the calorie count of shorter recipes is less than the calorie count for longer recipes.

## Framing a Prediction Problem

I will predict the calorie count of a recipe. This is a regression problem since calorie count is a quantitative value. I chose calorie count as my response variable because it is the most important nutritional information that people look at when judging a recipe. I also chose it because earlier in the project I found statistical evidence that the calorie count of a recipe was related to the cooking time of that recipe. Since this is a regression problem, I will use RMSE as my evaluation metric. I chose RMSE over R2 because RMSE allows me to compare model performance while also assessing on average how many calories my model misses the ground truth calories by. The R2 would only let me assess my model performance between my baseline and final models.

At the time of prediction all of the information in the cleaned dataset is available except for any nutrition information. This means I can not use carbohydrates count of a recipe to estimate the calorie count in that recipe. This is because all nutritional information is connected to calorie count so you can not have one without the other.

### Training and Test Splits

Before creating my models. I split the dataset into a training dataset and a test dataset. The training dataset is 75% of the total dataset and the test dataset is the other 25% of the total dataset.

## Baseline Model

My baseline model uses a Linear Regression model. The features I am using to predict calorie count are *rounded_average_rating* which is an ordinal feature, and *minutes* which is a quantiative feauture.

I applied an OrdinalEncoder to the *rounded_average_rating* in order to conserve the hierarchial nature of the qualitative data, and I left the *minutes* feature untouched.

The **RMSE** score for my baseline model on the test set was **203.7**. This means that my model is, on average, missing the ground truth calorie count by about 204 calories. This leads me to believe that my model is not very good since this is a quite large margin to miss the true calorie count by. This could be due to the lack of complexity of the model or a lack of correlation between the features and the response variable.

## Final Model

I believe that my baseline model did not perform well due to its lack of complexity. So I've decided to add more features from the dataset to try and fix this problem.

### n_steps

First, let's plot the Calorie Count vs. Number of Steps for each recipe in the cleaned dataset:

<iframe
  src="assets/calorie_n_steps_scatter_trendline.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

The linear trendline in the above graph shows that there may be a positive relationship between Number of Steps and Calorie Count. So, it may be useful to use this quantitative feature in the final model.

### n_ingredients

Now, let's plot the Calorie Count vs. Number of Ingredients for each recipe in the cleaned dataset:

<iframe
  src="assets/calorie_n_ingredients_scatter_trendline.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

Again, the linear trendline in the graph shows taht there may be a positive relationship between Number of Ingredients and Calorie Count. So I will also include this quantiative feature in the final model.

### minutes binarizer

In addition to these new features, I will also add a nominal binary feature for minutes in addition to our quantitative minutes feature. This feature will be 0 or 1 depending on the threshold hyperparameter which will be tuned later in the final model. I chose this feature because earlier in the project we saw that there is a difference in calorie count between "longer" and "shorter" recipes so it may be useful to add a binarizer which distinguishes between these two types of recipes.


### Standardization

Since my final model now includes multiple quantitative features which are all on different scales, I will transform these features using a StandardScaler to normalize these features to the same scale. By standardizing each feature's scale the model will not focus on one of the quantitative features due to its larger scale.

### Final Model Features and Predictor

So, my final model will *rounded_average_rating*, *minutes*, *n_steps*, *n_ingredients*, and *min_binarized* as its features.

I used a *Ridge Regression* model for my predictor because there is some multicollinearity in my feature space due to the multiple uses of *minutes* and because of the amount of features in my model. A linear regression model would assign large coefficients to the correlated features, leading to worse performance. A Ridge Regression model will penalize these large coefficients and discourage reliance on any single feature.

In order to further improve my final model I will tune the **minute binarizer threshold** and the **alpha value** of the Ridge Regression predictor. I will use GridSearchCV to systematically test each combination of hyperparameters using cross-validation to see wich combination performs the best on the validation set in the overall training set.

After performing this grid search, the best combination of hyperparamters was **90** for the *minute binarizer threshold* and **10** for the *alpha value*.

### Final Model Performance

After transforming all of the features and training the model on the complete training dataset using the best hyperparameters, the RMSE of the final model on the test dataset was **198.2**. This is a slight improvement over the baseline model since the RMSE decreased by about 5 calories. This means that the final model only misses the ground truth calorie count by 198 calories instead of 203 calories, like the baseline model did. This is a slight improvement, but both models still significantly miss the true calorie count of each recipe.

## Fairness Analysis

For the fairness analysis, I split the recipes into two groups: recipes with low rounded average ratings ( <= 3) and recipes with high rounded average ratings ( > 3).

I will use RMSE as my evaluation metric to stay consistent with my evaluation metric for scoring my baseline and final models. 

**Null Hypothesis**: The model is fair. The RMSE for low-rated and high-rated recipes is the same.

**Alternate Hypothesis**: The model is not fair. The RMSE for low-rated recipes is different than the RMSE for high-rated recipes.

**Test Statistic**: Absolute difference in RMSE between low and high rated recipes.

**Significance Level**: 0.05

To perform this fairness analysis I will classify each rating in the test dataset as low or high based on the previously stated threshold. Then I will shuffle this classifiation 1000 times to obtain 1000 simulated test statistics.

After running the permutation test, the observed statistic was **2.03** which gives a p-value of **0.724** when compared to the simulated test statistics. This means that we fail to reject the null hypothesis and conclude that there is not enough statistical evidence to say that the model is unfair.