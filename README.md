# Crime Analysis USA

## Project Overview
This project analyzes crime data from the United States to identify patterns, trends, and factors influencing crime rates, police response times, and judicial outcomes. The analysis is performed using a Jupyter Notebook (`Crime_Analysis_USA.ipynb`) and utilizes various data science libraries for data manipulation, cleaning, and visualization.

## Dataset
The analysis is based on the `crime_data_USA.csv` dataset, which includes the following attributes:
*   **Crime Type:** The category of the crime (e.g., Theft, Homicide, Fraud).
*   **Location:** City and State where the crime occurred.
*   **Demographics:** Age and gender of both victims and perpetrators.
*   **Status:** Arrest, Judicial, and Investigation statuses.
*   **Metrics:** Police response time, property value, stolen value, and injury severity.

## Key Features of the Analysis
*   **Data Cleaning:** Handling missing values, removing duplicates, and correcting data types.
*   **Exploratory Data Analysis (EDA):** Visualizing crime distributions by type and state.
*   **In-depth Analysis:** Examining the relationship between police response times and case outcomes, and the impact of property value on investigations.
*   **Correlation Analysis:** Investigating dependencies between different variables using heatmaps.

## Dependencies
To run this notebook, you will need the following Python libraries:
*   `pandas`
*   `numpy`
*   `matplotlib`
*   `seaborn`
*   `scikit-learn`

You can install these dependencies using pip:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

## Usage
1.  Ensure you have the `crime_data_USA.csv` file available (the notebook expects it in a specific path, you may need to adjust the file path in the `pd.read_csv` call).
2.  Open `Crime_Analysis_USA.ipynb` in Jupyter Notebook or Google Colab.
3.  Run the cells sequentially to reproduce the analysis and visualizations.

## Project Structure
*   `Crime_Analysis_USA.ipynb`: The main analysis notebook.
*   `README.md`: This file, providing an overview of the project.
*   `REPORT.md`: A detailed report of the findings and methodology.
