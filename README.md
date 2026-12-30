A Google Colab notebook that uses [Microsoft's Aurora](https://github.com/microsoft/aurora) and a regional subset of ERA5 data to perform weather forecasting on a free-tier GPU, reducing the computational requirements compared with global forecasting, which typically needs ~32–40 GB of VRAM.

## Overview

The notebook performs the following steps:

1. **Install dependencies and configure credentials** for accessing ERA5 data through the Climate Data Store (CDS).
2. **Fetch ERA5 data and static fields** for a selected region, including the required atmospheric variables.
3. **Prepare Aurora inputs** by mapping ERA5 variables, adjusting the grid to the model's patch size, and matching static fields to the selected region.
4. **Load Aurora 1.5 and run the regional forecast** using the pretrained checkpoint in FP32.
5. **Visualize forecasts against ERA5** to compare predicted and reference atmospheric fields.
6. **Evaluate forecast errors** at T+6h using MAE, RMSE, bias, and maximum error, with visualizations of prediction differences.

## Usage

1. Open the notebook in Google Colab.
2. Select a **GPU runtime** (*Runtime → Change runtime type*).
3. Register at the [Climate Data Store](https://cds.climate.copernicus.eu/) and accept the terms of use for the ERA5 single-levels and pressure-levels datasets.
4. Obtain your API key from your [CDS profile page](https://cds.climate.copernicus.eu/profile)
5. Add the key as a secret named `CDSAPI_KEY` (sidebar key icon > Add new secret), with Notebook access enabled
6. Run **Runtime → Restart session and run all**

## Configuration

* **Forecast region**: Edit `AREA` in section 2 (`[North, West, South, East]`, degrees). Keep longitudes positive (0-360)
* **Forecast length**: Edit `STEPS` in section 4. Each step is 6 hours; `STEPS=1` gives 6 hourly predictions, `STEPS=40` gives the full 240h/10-day forecast

## Results & Visualizations

### Comparison of Aurora 1.5 Predictions vs Corresponding ERA5 Reference Fields

![Comparison of Aurora 1.5 Predictions vs Corresponding ERA5 Reference Fields](assets/comparison.png) 
*T+6h forecast differences between Aurora 1.5 predictions and ERA5 with MAE*

## Notes & Limitations

* **Model and data compatibility:** Aurora 1.5 is fine-tuned on IFS data. Its accuracy when using ERA5 inputs is not guaranteed to match its performance on the original training data.
* **Regional boundary effects:** Predictions near the cropped region's edges have less neighbouring spatial context and may show larger errors. Downloading a wider region can help reduce these effects within the area of interest.
* **Research application:** This is an experimental forecasting pipeline, not an operational weather forecasting service.
