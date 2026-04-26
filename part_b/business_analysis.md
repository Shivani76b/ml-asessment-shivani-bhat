# Business Case Analysis

## B1. Problem Formulation 

### B1(a)

The target variable is the items_sold : which is the number of items sold in  store for a given month.

The input features would be store location, store size, promotion type, month, footfall, competition density and customer demographics.

This is a regression problem because we are predicting a number which is items sold and not a category.
We would also treat it is a classification problem if we just want to predict which promotion to run, but since we want to maximise items sold, regression makes more sense.


### B1(b)

Items sold is a better target than revenue because revenue depends on the price of the products which can change.
Two stores can have the same revenue but very different number of items sold depending on what was sold in their store.
Items sold is a more direct and stable measure of how well a promotion is working.

The broder principle here is that the target variable should directly reflect whta the business is trying to achieve.
Rwvenue can be misleading because a single expensive item can inflate the revenue.
Items sold gives a clearer picture of customer response to the promotion.


### B1(c)

A single global model would not work well because stores in different locations behave very differently.
A rural store and an urban store will respond differently to the same promotion.

A better approach would be to train seperate models for each location type : one for urban, one for semi-urban and one for the rural stores.
This way each model learns the patterns specific to that type of store.

Another option is to use location type as a feature and let the model learn the differences automatically.
But seperate nodels would give more accurate and trageted recommendations.


## B2. Data and EDA Strategy

### B2(a)

The 4 tables can be joined like this :
- transactions + store attributes joined on store_id
- transactions + promotion details joined on promotion_id
- transactions + calender joined on date

The final dataset should have one row per store per month.
Aggregations would include total items sold per store per month and average footfall per month.

### B2(b)

Four EDA analysis I would do :
1. Plot items sold by promotion type to see which promotion works best overall.
2. Plot items sold by location type to see if urban stores sell more than the rural ones.
3. Check correlation between competition density and items sold to see if competition affects sales.
4. Plot items sold over time to check for seasonal trends like festivals or month end spikes.

These findings would help decide which features to include and whether to create nwe ones like is_festival or is_month_end.

### B2(c)

Since 80% of the transactions have no promotion the model might learn to ignore promotions altogether.
It would just predict avarage sales without understanding promotion impact.

To fix this I would oversample the promoted transactions or give them more weught during training.
I could also create a seperate analysis just for promoted vs non-promoted sales to understand the difference better.


## B3. Model Evaluation and Deployment

### B3(a)

Since the data is time based a random split would let future data leak into training which is unrealistic.
Instead I would train on the first 2 years and test on the last year.

Metrics I would use :
- RMSE to measure average prediction error in terms of items sold.
- MAE to understand how far off predictions are on average.
- A lower RMSE and MAE means the model is recommending promotions more accurately.


### B3(B)

I would look at the future importances of the model to see which features drove the recommendations.

In december is_festival and is_month_end are likely high which pushes the model towards Loyalty Points Bonus.
In March those features are low and competition density might be higher which pushes towards Flat Discount.

I would show the marketibg team a simple table of top features and their values for each month.
This makes it easy to explain why the model made different recommendations for the same store.


### B3(c)

To deploy the model i would save it using pickle or joblib so it can be loaded without retraining.

At the start of every month the new store data would be collected, cleaned and fed into the saved model to get recommendations for all 50 stores.

For monitoring I would track the difference between predicted and actual items sold every month.
If the erroe starts increasing signifucantly it means the model is no longer accurate and needs retarining.
I would set a threshold like if RMSE increases by 20% compared to the original then trigger retraining.

