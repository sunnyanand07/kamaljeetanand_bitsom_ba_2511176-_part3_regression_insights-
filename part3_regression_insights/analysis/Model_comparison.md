# Model Comparison

## Model 1: Monthly Sales vs Marketing Spend

### Variables Used

* Dependent Variable: Monthly Sales
* Independent Variable: Marketing Spend

### R-Squared

0.1672

### Significant Variables

* Marketing Spend

### Business Usefulness

This model shows that marketing spend has a positive and statistically significant relationship with monthly sales.

### Limitations

The model explains only 16.72% of the variation in monthly sales and does not account for other important business factors.

---

## Model 2: Monthly Sales vs Footfall

### Variables Used

* Dependent Variable: Monthly Sales
* Independent Variable: Footfall

### R-Squared

0.7362

### Significant Variables

* Footfall

### Business Usefulness

This model demonstrates that customer traffic is strongly associated with monthly sales and is a useful predictor of store performance.

### Limitations

The model focuses only on footfall and ignores operational and customer-related variables.

---

## Model 3: Multiple Regression Model

### Variables Used

* Dependent Variable: Monthly Sales
* Marketing Spend
* Footfall
* Inventory Availability Percentage
* Dummy_Airport
* Customer Rating

### R-Squared

0.8165

### Significant Variables

* Marketing Spend
* Footfall
* Inventory Availability Percentage
* Dummy_Airport
* Customer Rating

### Business Usefulness

This model provides the strongest explanation of monthly sales performance because it considers multiple business drivers simultaneously.

### Limitations

The model identifies statistical associations but does not prove causation. Other factors not included in the dataset may also influence sales performance.

---

## Final Model Selection

The Multiple Regression Model was selected as the final model because it achieved the highest R-Squared value (0.8165\) and included multiple statistically significant predictors.

Compared with the simple regression models, the multiple regression model provides a more comprehensive understanding of the factors associated with monthly sales performance.
