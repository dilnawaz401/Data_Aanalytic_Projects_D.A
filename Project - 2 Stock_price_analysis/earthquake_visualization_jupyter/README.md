# Earthquake Data Visualization (Jupyter Notebook)

## Files
- `Earthquake_Data_Visualization.ipynb` — complete notebook with step-by-step analysis and charts.
- `data/earthquakes_sample.csv` — illustrative sample dataset.
- `requirements.txt` — Python dependencies.

## Run in VS Code
1. Extract the ZIP.
2. Open the extracted folder in VS Code.
3. Install the Jupyter extension in VS Code if it is not already installed.
4. Open a terminal in the project folder.
5. (Recommended) Create and activate a virtual environment:
   ```bash
   python -m venv venv
   venv\Scripts\activate
   ```
6. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
7. Open `Earthquake_Data_Visualization.ipynb`.
8. Select the Python kernel/environment and click **Run All**.

## Dataset warning
The bundled CSV contains illustrative sample records for testing the notebook. It is not an official USGS earthquake catalog. For real analysis, download a CSV from https://earthquake.usgs.gov/earthquakes/search/ and load it in the notebook. USGS exports may use `depth`; rename it to `depth_km` as shown in the notebook.
