## Dummy Variable Approach

The categorical variable store_type was converted into dummy variables before running regression.

The original categories were:

- Residential
- Airport
- High Street
- Mall

Residential was selected as the reference category.

The following dummy variables were created:

- Dummy_Airport
- Dummy_Highstreet
- Dummy_Mall

A value of 1 indicates that the store belongs to that category, while 0 indicates otherwise.

Residential stores are represented when all dummy variables equal 0.

This approach avoids the dummy variable trap and allows regression coefficients to be interpreted relative to Residential stores.

# Model Equations

## Simple Regression Model 1

### Monthly Sales vs Marketing Spend

Regression Equation:

Monthly Sales = 560777.34 + (2.1295 × Marketing Spend)

### Business Interpretation

Marketing spend has a positive relationship with monthly sales. Stores that invest more in marketing generally achieve higher sales performance. This suggests that marketing activities help attract customers and support revenue growth.

---

## Simple Regression Model 2

### Monthly Sales vs Footfall

Regression Equation:

Monthly Sales = 446410.58 + (35.6780 × Footfall)

### Business Interpretation

Footfall has a strong positive relationship with monthly sales. Stores that attract more visitors tend to generate significantly higher sales. Customer traffic appears to be one of the most important drivers of store performance.

---

## Multiple Regression Model

Regression Equation:

Monthly Sales =
83914.59

* (1.2062 × Marketing Spend)
* (33.4851 × Footfall)
* (3000.7841 × Inventory Availability Percentage)
* (10915.394 × Customer Rating)
* (26249.0164 × Dummy_Airport)

---

## Business Interpretation of Variables

### Marketing Spend

Coefficient = 1.2062

Marketing investment is positively associated with sales performance. Stores that spend more on marketing tend to achieve higher monthly sales, indicating that marketing contributes to business growth.

### Footfall

Coefficient = 33.4851

Footfall is the strongest predictor in the model. Stores with higher customer traffic consistently generate higher sales, suggesting that attracting more customers can have a substantial impact on revenue.

### Inventory Availability Percentage

Coefficient = 3000.7841

Inventory availability has a positive relationship with sales. Stores that maintain better product availability are more likely to satisfy customer demand and achieve stronger sales performance.

### Customer Rating

Coefficient = 10915.394

Customer rating is positively associated with monthly sales. Stores with higher customer satisfaction levels tend to perform better, indicating that customer experience is an important business driver.

### Dummy_Airport

Coefficient = 26249.0164

Airport stores are associated with higher monthly sales compared with Residential stores after accounting for other factors in the model. This suggests that store location may influence customer purchasing behaviour and sales performance.

---

## Dummy Variable Approach

The categorical variable Store Type was converted into dummy variables before running the regression analysis.

Original categories:

* Residential
* Airport
* High Street
* Mall

Dummy variables created:

* Dummy_Airport
* Dummy_HighStreet
* Dummy_Mall

Residential was selected as the reference category.

A value of 1 indicates that a store belongs to the corresponding category, while a value of 0 indicates otherwise.

Residential stores are represented when all dummy variables are equal to 0.

This approach avoids the dummy variable trap and allows store categories to be compared against a common reference category.

---

## Final Model Selected

The Multiple Regression Model was selected as the final model.

### Reason for Selecting the Final Model

The multiple regression model achieved the highest R-Squared value of 0.8166, meaning it explains approximately 81.66% of the variation in monthly sales.

Compared with the simple regression models, it provides a more complete understanding of sales performance because it considers multiple business drivers simultaneously, including marketing investment, customer traffic, inventory availability, customer satisfaction, and store type.

The model offers the strongest support for business decision-making and was therefore selected as the final model.
