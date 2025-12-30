# AI-Powered Sales Forecasting

## Code Flow Description

### Libraries Used
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- prophet

### Model Used
- **Prophet** (for time series sales forecasting)

### Flow of Code
1. **Data Collection & Loading**: Loads sales data from CSV files.
2. **Data Preprocessing**: Cleans and preprocesses the data, handles missing values, and formats dates.
3. **Exploratory Data Analysis (EDA)**: Analyzes sales trends and seasonality.
4. **Feature Engineering**: Creates new features such as lag features, rolling averages, and date-based features.
5. **Model Building**: Trains a Prophet model to predict future sales and evaluates its performance.
6. **Forecasting & Visualization**: Generates sales forecasts and visualizes actual vs. predicted sales.