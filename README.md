Title:

Predictive Model Using Titanic Dataset


Objective:

The objective of this project is to build a predictive model using the Titanic dataset to predict whether a passenger survived or not based on different features such as age, gender, passenger class, fare, etc.


Approach:

The Titanic dataset was loaded using Pandas.

Data exploration was performed using functions like head(), info(), and describe().

Missing values were handled:

Age column was filled with the mean value.

Embarked column was filled with the most frequent value.

Cabin column was dropped due to too many missing values.

Categorical variables such as Sex and Embarked were encoded using Label Encoding.

The dataset was split into training (80%) and testing (20%) sets.

A Logistic Regression model was trained using Scikit-learn.



Model Performance

The model was evaluated using:

Accuracy

Mean Squared Error (MSE)

R² Score

The model achieved approximately 80% accuracy, showing that it can reasonably predict passenger survival.



Observations:

Gender and passenger class strongly influence survival.

Female passengers had higher survival rates.

Passengers in higher classes had better chances of survival.



Conclusion:

The Logistic Regression model successfully predicted passenger survival with good accuracy. Further improvements can be made using more advanced models such as Random Forest or Gradient Boosting.
