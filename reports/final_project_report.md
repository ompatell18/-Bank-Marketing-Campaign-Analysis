
# Bank Marketing Campaign Effectiveness Analysis

## 1. Project Overview

Objective:
Analyse bank marketing campaign data and predict whether
customers will subscribe to a term deposit.

Dataset: Bank Marketing Dataset (UCI)
Total Records: 45211
Total Features: 17

## 2. Business KPIs

                      KPI        Value
          Total Customers 45211.000000
     Subscribed Customers  5289.000000
 Non-Subscribed Customers 39922.000000
  Overall Conversion Rate    11.698480
     Average Customer Age    40.936210
  Average Account Balance  1362.272058
Average Campaign Contacts     2.763841

## 3. Machine Learning Model Comparison

              Model  Accuracy  Precision  Recall  F1 Score
Logistic Regression    0.7557     0.2669  0.6229    0.3737
      Random Forest    0.8284     0.3623  0.6144    0.4558

## 4. Top Customer Segments

  segment   category  total_customers  subscribed  subscription_rate
 poutcome    success             1511         978              64.73
      job    student              938         269              28.68
      job    retired             2264         516              22.79
 poutcome      other             1840         307              16.68
      job unemployed             1303         202              15.50
education   tertiary            13301        1996              15.01
  marital     single            12790        1912              14.95
  contact   cellular            29285        4369              14.92
      job management             9458        1301              13.76
education    unknown             1857         252              13.57

## 5. Monthly Campaign Analysis

       total_customers  subscribed  subscription_rate
month                                                
jan               1403         142              10.12
feb               2649         441              16.65
mar                477         248              51.99
apr               2932         577              19.68
may              13766         925               6.72
jun               5341         546              10.22
jul               6895         627               9.09
aug               6247         688              11.01
sep                579         269              46.46
oct                738         323              43.77
nov               3970         403              10.15
dec                214         100              46.73

## 6. Contact Channel Analysis

           total_customers  subscribed  subscription_rate
contact                                                  
cellular             29285        4369              14.92
telephone             2906         390              13.42
unknown              13020         530               4.07

## 7. Age Group Analysis

           total_customers  subscribed  subscription_rate
age_group                                                
Below 25               809         207              25.59
25-35                16098        1982              12.31
36-45                13856        1301               9.39
46-55                 9548         893               9.35
Above 55              4900         906              18.49

## 8. Feature Importance

         Feature  Importance
poutcome_success      0.1150
 contact_unknown      0.1012
         balance      0.0922
             age      0.0910
             day      0.0768
           pdays      0.0689
     housing_yes      0.0655
        campaign      0.0428
        previous      0.0326
       month_may      0.0272

## 9. Business Recommendations

                                           Finding                                     Business Recommendation
            Students have a high subscription rate           Consider targeted campaigns for student customers
                  Cellular contact performs better            Evaluate cellular as a preferred contact channel
Previous successful campaigns show high conversion     Prioritise customers with previous successful responses
        Some months have higher subscription rates Plan campaign resources around historically stronger months
  Repeated campaign contacts show lower conversion         Avoid excessive repeated calls to the same customer
  Younger customers show higher subscription rates                      Test age-specific marketing strategies

## 10. Conclusion

The project involved data understanding, data cleaning,
exploratory data analysis, SQL analysis, data visualisation,
machine learning and business recommendations.

Logistic Regression and Random Forest were trained and
evaluated using accuracy, precision, recall and F1-score.

The analysis provides insights into customer segments,
campaign performance and factors useful for predicting
term deposit subscriptions.

Further validation through controlled marketing campaigns
is recommended before implementing business strategies.
