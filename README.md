# Nighttime Light Intensity & Urbanization Level in Hanoi (2015–2025)

## 1. Overview
This repository contains the Python code (Google Colab notebook) used to analyze the spatial and temporal relationship between Nighttime Light (NTL) intensity and urban spectral indices (**NDBI**, **IBI**, **EBBI**) in Hanoi from **2015 to 2025**. The pipeline integrates **Principal Component Analysis (PCA)** and **Random Forest Regression** to model urban dynamics and map spatial residuals.

## 2. Main Workflow (`NTL_NDBI_1.ipynb`)
* **Spatial Alignment & Preprocessing:** Resamples NDBI, IBI, and EBBI rasters to match the spatial grid of NTL data (`Resampling.average`) and filters valid pixels (`NTL > 0`, `-1 < NDBI < 1`).
* **Bivariate Correlation Analysis:** Computes annual Pearson correlation coefficients ($r$) between NTL and each individual index (NDBI, IBI, EBBI).
* **PCA Feature Extraction:** Standardizes indices and extracts 3 principal components (`PC1_Urban`, `PC2`, `PC3`), calculating average loadings and explained variance across 2015–2025.
* **Linear Regression Dynamics:** Tracks annual coupling trajectory ($R^2$ and regression slope $\beta$) between `PC1_Urban` and NTL.
* **Random Forest Residual Mapping & Evaluation:** Trains annual Random Forest regressors (`n_estimators=100`, `max_depth=15`, `min_samples_split=10`, sample up to 50,000 pixels) to predict NTL from `PC1_Urban`, evaluate $R^2$ and RMSE, and export spatial residual maps.

## 3. Input Data Structure
Place the GeoTIFF files for each year (2015–2025) in the working directory (`/content/drive/MyDrive/NTL_NDBI` when running on Google Colab):
* `Hanoi_NTL_<YEAR>.tif`
* `Hanoi_NDBI_<YEAR>.tif`
* `Hanoi_IBI_<YEAR>.tif`
* `Hanoi_EBBI_<YEAR>.tif`

*(Note: If raster datasets exceed GitHub file limits, please download them from: `[Dán link Google Drive / Zenodo của bạn vào đây]`)*

## 4. Key Outputs
* `Pearson_Correlation_NTL_Indices.csv` — Annual Pearson correlation table.
* `PCA_Table_3b_Loadings.csv` — Average PCA loadings and explained variance (2015–2025).
* `Hanoi_Residual_Map_<YEAR>.tif` — Annual spatial residual GeoTIFF maps (`NoData = -9999.0`).
* `Figure_4_Regression_Dynamics_R2_Slope_2015_2025.png` — High-resolution (300 DPI) chart of annual $R^2$ and Slope ($\beta$).

## 5. How to Run
1. Open `NTL_NDBI_1.ipynb` in **Google Colab** (click the *"Open in Colab"* badge at the top of the notebook).
2. Mount Google Drive and ensure `folder_path` points to the folder containing your input `.tif` files.
3. Run all cells (`Runtime` -> `Run all`). Required library installed automatically in the first cell: `rasterio` (along with standard Colab packages: `numpy`, `pandas`, `matplotlib`, `seaborn`, `scipy`, `scikit-learn`).
