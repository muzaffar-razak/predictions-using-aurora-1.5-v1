Regional weather forecast using Microsoft Aurora 1.5 and a regional subset of ERA5 data, built to run on a free-tier GPU instead of the ~32-40GB VRAM a global forecast needs.

## Notebook

Open `aurora-1.5_regional-weather-forecasting.ipynb` in Google Colab, with a GPU runtime enabled.

## Setup

* register at the [Climate Data Store](https://cds.climate.copernicus.eu/) and accept the terms of use for the ERA5 single-levels and pressure-levels datasets
* get your API key from your [CDS profile page](https://cds.climate.copernicus.eu/profile)
* in Colab, add the key as a secret named `CDSAPI_KEY` (sidebar key icon > Add new secret), with Notebook access enabled
* run the notebook top to bottom

If you fork or clone this repo, use your own CDS key. Nothing here grants access to CDS data.

## What It Does

1. **Setup** - installs dependencies and configures CDS credentials
2. **Fetch ERA5 Data and Static Fields** - downloads a regional ERA5 subset (default: Central/South Asia) and Aurora's static-variables pickle
3. **Prepare Aurora Inputs** - maps ERA5 variables to Aurora's names, trims the grid to the patch size, slices the static fields to match the region
4. **Load Aurora 1.5 and Run the Regional Rollout** - loads the checkpoint in FP32 and runs a short rollout
5. **Visualize Forecasts Against ERA5** - plots predictions next to matching ERA5 fields
6. **Evaluate T+6h Forecast Error** - computes MAE, RMSE, bias, and max error against ERA5, and plots the difference on a tight color scale

## Configuration

* region: edit `AREA` in section 2 (`[North, West, South, East]`, degrees). Keep longitudes positive (0-360)
* forecast length: edit `STEPS` in section 4. Each step is 6 hours; `STEPS=1` gives 6 hourly predictions, `STEPS=40` gives the full 240h/10-day forecast

## Limitations

* Aurora 1.5 is fine-tuned on IFS data; accuracy on ERA5 input is not guaranteed to match
* predictions near the edge of the cropped region lose neighboring context the model would have globally, and show larger error there. Pad the download region beyond your area of interest if you need clean edges
* this is a research model, not an operational forecasting service

## Acknowledgments

Built on [Microsoft's Aurora](https://github.com/microsoft/aurora) and the Aurora 1.5 tutorial. ERA5 data from the Copernicus Climate Data Store.