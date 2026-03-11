# WHO-Disease-Surveillance-Dashboard
A comprehensive disease surveillance dashboard accessing the WHO Global Health Observatory database featuring 500+ diseases with precise age analysis and ML predictions.

Key Features:

1. Complete Disease Coverage:
   
    - 500+ WHO-tracked diseases, including COVID-19, influenza, malaria, HIV/AIDS, cancers, cardiovascular diseases, and more
    - Real-time data from WHO GHO API
    - Organized into 20+ disease categories
  
2. Ultra-precise Age Analysis

    - 5-year age group intervals (0-4 through 85+)
    - Age-specific incidence rates (per 100,000 population)
    - Age-standardized rates using the WHO standard population
    - 95% confidence intervals for age estimates
    - Mean/median age calculations
    - Age pyramid visualization
  
3. Temporal Analysis

    - Yearly trend analysis with multiple chart types
    - Growth rate calculations
    - Peak year identification
    - Regional comparisons
  
4. Machine Learning

    - Linear regression for trend forecasting
    - Polynomial regression for non-linear trends
    - Random Forest for robust predictions
    - Model metrics: R², MAE, RMSE, MAPE

5. Interactive Features:

   - Filter by WHO region, country, year range
   - Search and category-based disease filtering
   - Color-coded alerts for significant changes
   - CSV/JSON data export

Sample Diseases Included:
- COVID-19, Influenza, Ebola, MERS
- Tuberculosis, Malaria, HIV/AIDS
- All cancers (30+ types)
- Cardiovascular diseases
- Neurological disorders
- Mental health conditions
- And 400+ more...

Built with:
- Python 3.8+
- Tkinter for GUI
- Pandas & NumPy for data analysis
- Matplotlib for visualizations
- Scikit-learn for ML models
- WHO GHO API for data

Perfect for:
- Epidemiologists tracking disease patterns
- Public health officials that are monitoring outbreaks
- Researchers analyzing age-specific trends
- Students learning epidemiology and data science
- Healthcare planners forecasting resource needs

