# Dataset Description

The dataset contains monthly performance data for 320 retail store observations and includes operational, marketing, customer, and sales-related variables.


# Dependent Variable

The dependent variable selected for regression analysis is:

* monthly_sales

This variable represents the business outcome that leadership wants to understand and improve.

# Potential Independent Variables

The following variables were identified as potential predictors of monthly sales:

* marketing_spend
* footfall
* avg_discount_pct
* staff_count
* inventory_availability_pct
* competitor_distance_km
* holiday_flag
* customer_rating
* region
* store_type

# Numerical Variables

The dataset contains the following numerical variables:

* marketing_spend
* footfall
* avg_discount_pct
* staff_count
* inventory_availability_pct
* competitor_distance_km
* holiday_flag
* customer_rating
* monthly_sales
* monthly_profit

# Categorical Variables

The following variables are categorical and may require transformation before regression analysis:

* region
* store_type
* store_id

## Cleaning Required:

- Missing value review
- Category standardization
- Outlier inspection.

# Variables Excluded from Regression

The variable store_id will not be used as a predictor because it is only a unique identifier and does not provide meaningful business information for explaining sales performance.