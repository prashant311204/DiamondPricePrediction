# Diamond Price Prediction

A Flask web app that estimates a diamond's price from its carat weight, measurements, cut, color, and clarity. The project includes a trained machine learning model and preprocessing pipeline.

**Author:** Prashant Kumar Puri  
**GitHub branch:** `main`  
**Live app:** [diamond-price-prediction-prashant.onrender.com](https://diamond-price-prediction-prashant.onrender.com/)

## Features

- Responsive home page and prediction form
- Price estimates from nine diamond attributes
- Training pipeline for data ingestion, preprocessing, and model selection

## Requirements

- Python 3.8 or newer
- pip

## Run locally

From the project root, create and activate a virtual environment, install the dependencies, and start Flask.

### Windows PowerShell

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python app.py
```

### macOS or Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python app.py
```

Open [http://127.0.0.1:5000](http://127.0.0.1:5000). Choose **Estimate a price**, enter the diamond details, and submit the form to see the estimated price.

## Prediction inputs

| Input | Expected value |
| --- | --- |
| Carat | Diamond weight in carats |
| Depth (%) | Diamond depth percentage |
| Table (%) | Diamond table percentage |
| Length, width, depth (mm) | Measurements in millimeters |
| Cut | Fair, Good, Very Good, Premium, or Ideal |
| Color | D through J |
| Clarity | I1, SI2, SI1, VS2, VS1, VVS2, VVS1, or IF |

The prediction pipeline loads `artifacts/preprocessor.pkl` and `artifacts/model.pkl`. Run the app from the project root so these relative paths resolve correctly.

## Train the model

The training pipeline reads `notebooks/data/gemstone.csv`, splits the data, fits the preprocessing pipeline and candidate regressors, and saves the selected model and preprocessor under `artifacts/`.

```bash
python -m src.pipelines.training_pipeline
```

The dataset file is required to train. The checked-in model and preprocessor can be used to run predictions without training again.

## Deploy to Render

The repository includes `render.yaml`, which configures a free Python web service on the `main` branch. Create a Blueprint in the Render dashboard and connect this GitHub repository; Render reads the Blueprint to install dependencies, run Gunicorn, and health-check the home page. The `.python-version` file pins the deployment runtime to Python 3.11.18, which supports the versions used to serialize the checked-in model.

## Project structure

```text
app.py                         Flask application
templates/                     Home page and prediction form
src/components/                Data ingestion, transformation, model training
src/pipelines/                 Training and prediction pipelines
artifacts/model.pkl            Trained prediction model
artifacts/preprocessor.pkl     Feature preprocessing pipeline
notebooks/                     Dataset and exploratory notebooks
```

## Notes

Predictions are estimates based on the model and values provided. They are for informational purposes and may differ from actual market offers.
