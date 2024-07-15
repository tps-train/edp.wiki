# Predict salary from job and location

```
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
from sklearn.preprocessing import LabelEncoder
from sklearn.metrics import mean_squared_error

# Sample data (you should replace this with your own dataset)
data = {
    'job': ['engineer', 'manager', 'developer', 'analyst', 'designer'],
    'location': ['NY', 'CA', 'TX', 'NY', 'CA'],
    'salary': [90000, 120000, 80000, 75000, 95000]
}

# Create a DataFrame from the sample data
df = pd.DataFrame(data)

# Encode categorical features (job and location)
le_job = LabelEncoder()
le_location = LabelEncoder()
df['job_encoded'] = le_job.fit_transform(df['job'])
df['location_encoded'] = le_location.fit_transform(df['location'])

# Split data into train and test sets
X = df[['job_encoded', 'location_encoded']]
y = df['salary']
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

# Create a linear regression model
model = LinearRegression()
model.fit(X_train, y_train)

# Make predictions on the test set
y_pred = model.predict(X_test)

# Calculate mean squared error
mse = mean_squared_error(y_test, y_pred)

# Print the model coefficients and mean squared error
print(f"Model coefficients: {model.coef_}")
print(f"Intercept: {model.intercept_}")
print(f"Mean squared error: {mse}")

# Example usage:
# To predict salary for a new job 'data scientist' in location 'TX':
new_job_encoded = le_job.transform(['data scientist'])[0]
new_location_encoded = le_location.transform(['TX'])[0]
predicted_salary = model.predict([[new_job_encoded, new_location_encoded]])[0]
print(f"Predicted salary for data scientist in TX: {predicted_salary:.2f}")
```