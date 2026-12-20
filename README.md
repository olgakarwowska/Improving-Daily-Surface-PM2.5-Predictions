Hello,

Thank you for showing interest in the Masters Thesis "Improving Daily Surface PM2.5 Predictions in Poland Using Machine Learning and Satellite Aerosol Optical Depth" by Olga Karwowska, supervised by Maarten Krol (Wageningen University & Resrearch) and Magdalena Reizer (Warsaw University of Technology).


This folder include + (/location):
1. Raw datasets used in this project (MODIS AOD data, CAMS AQ Forecast and Reanalysis, ERA5 weather reanalysis, surface PM2.5 measurements and station metadata in Poland) (/raw datasets)

2. Processed datasets, which contain raw datasets matched to the points used for forecast validation of developed models (/processed datasets)

3. JupyterNotebook scripts, used while working on this project (/scripts)

4. All results obtained in this projects (/results)

5. All models developed in this project (/trained models)

6. Final thesis presentation in a PowerPoint format (/report)

7. Scientific report in a .pdf and .docx formats (/report)


Additional information to this folder contents:

1. Datasets sources:
Modis Staelite Aerosol Optical Depth (ADO) data (2013-2024), https://ladsweb.modaps.eosdis.nasa.gov/archive/allData/61/MOD04_3K/
Lyapustin, A. (2023). MODIS/Terra+Aqua AOD and water vapor from MAIAC, daily L3 global 0.05Deg CMG V061 [Data set]. NASA Land Processes Distributed Active Archive Center. https://doi.org/10.5067/MODIS/MCD19A2CMG.061

CAMS forecasts (2023-2024) surface PM2.5 concentrations https://ads.atmosphere.copernicus.eu/datasets/cams-europe-air-quality-forecasts?tab=overview
Copernicus Atmosphere Monitoring Service (2020): CAMS European air quality forecasts. Copernicus Atmosphere Monitoring Service (CAMS) Atmosphere Data Store, DOI: 10.24381/a4005cee 
METEO FRANCE, Institut national de l'environnement industriel et des risques (Ineris), Aarhus University, Norwegian Meteorological Institute (MET Norway), Jülich Institut für Energie- und Klimaforschung (IEK), Institute of Environmental Protection – National Research Institute (IEP-NRI), Koninklijk Nederlands Meteorologisch Instituut (KNMI), Nederlandse Organisatie voor toegepast-natuurwetenschappelijk onderzoek (TNO), Swedish Meteorological and Hydrological Institute (SMHI), Finnish Meteorological Institute (FMI), Italian National Agency for New Technologies, Energy and Sustainable Economic Development (ENEA) and Barcelona Supercomputing Center (BSC) (2022): CAMS European air quality forecasts, ENSEMBLE data. Copernicus Atmosphere Monitoring Service (CAMS) Atmosphere Data Store (ADS). URL: https://ads.atmosphere.copernicus.eu/datasets/cams-europe-air-quality-forecasts 

CAMS reanalysis (2013-2022) https://ads.atmosphere.copernicus.eu/datasets/cams-europe-air-quality-reanalyses?tab=overview
Institut national de l'environnement industriel et des risques (Ineris), Aarhus University, Norwegian Meteorological Institute (MET Norway), Jülich Institut für Energie- und Klimaforschung (IEK), Institute of Environmental Protection – National Research Institute (IEP-NRI), Koninklijk Nederlands Meteorologisch Instituut (KNMI), METEO FRANCE, Nederlandse Organisatie voor toegepast-natuurwetenschappelijk onderzoek (TNO), Swedish Meteorological and Hydrological Institute (SMHI), Finnish Meteorological Institute (FMI), Italian National Agency for New Technologies, Energy and Sustainable Economic Development (ENEA) and Barcelona Supercomputing Center (BSC) (2022): CAMS European air quality forecasts, ENSEMBLE data. Copernicus Atmosphere Monitoring Service (CAMS) Atmosphere Data Store (ADS). URL: https://ads.atmosphere.copernicus.eu/datasets/cams-europe-air-quality-reanalyses 
Copernicus Atmosphere Monitoring Service (2021): CAMS European air quality reanalyses. Copernicus Atmosphere Monitoring Service (CAMS) Atmosphere Data Store, DOI: 10.24381/7cc0465a 

ERA5 reanalysis weather data (daily mean values, 2013-2024) (temperature (2m), u and v wind speed (10m), 2m dewpoint temperature, boundary layer height, mean sea level presure, total precipitation
https://cds.climate.copernicus.eu/datasets/derived-era5-land-daily-statistics?tab=overview
Copernicus Climate Change Service, Climate Data Store, (2024): ERA5-land post-processed daily-statistics from 1950 to present. Copernicus Climate Change Service (C3S) Climate Data Store (CDS), DOI: 10.24381/cds.e9c9c792 (Accessed on DD-MMM-YYYY)
Muñoz Sabater, J., Comyn-Platt, E., Hersbach, H., Bell, B., Berrisford, P., Biavati, G., Horányi, A., Muñoz Sabater, J., Nicolas, J., Peubey, C., Radu, R., Rozum, I., Schepers, D., Simmons, A., Soci, C., Dee, D., Thépaut, J-N., Cagnazo, C., Cucchi, M. (2024): ERA5-land post-processed daily-statistics from 1950 to present. Copernicus Climate Change Service (C3S) Climate Data Store (CDS), DOI: 10.24381/cds.e9c9c792 

Measoured PM2.5 surface concentrations (2013-2024), https://powietrze.gios.gov.pl/pjp/archives

2. Processed datasets contents:
df_train_additional.csv; training dataset extracted from the dataset without AOD
df_train_main.csv; training dataset extracted from the dataset wit AOD
df_val_additional.csv; validation dataset extracted from the dataset without AOD
df_val_main.scv; validation dataset extracted from the dataset with AOD
PM25_t+1_nearest_aod_cams_weather.csv; dataset containing all datasets (main dataset)matched to the measurements station locations
PM25_t+1_nearest_cams_weather.csv; dataset containing all datasets except AOD (additional dataset) matched to the measurements station locations


3. Scripts contents: File data_preprocessin.ipynb; this file contains all dataset meargning and creating the processed datasets available in the folder (/processed datasets)

File models_training_validation.ipynb; this file contains splitting datasets into the training/validation subsets, model training and evalution

File result_analysis.ipynb; this file contains additional data plotting 


4. Results;
/results/results values contains all numerical model outputs in a .csv format
/results/results plots contains all result visualisations (scatterplots and timeseries) in a .png format

5. Models developed in this project; models are separated by the model type (Linear regression: LR, Random Forest: RF, neural networks (MLP) and dataset used (Main Dataset, containing AOD and Additional Dataset, not containing AOD). Models are saved in a .pkl format (pickle Python library) and can be extracted using: with open("C:\path\model.pkl", "rb") as f:
    model = pickle.load(f)

6. Final thesis presentation -/-

7. Scientific report -/-




This project concluded in a final thesis presentation on 24.08.2026.



For any questions you can contact the author at olga.m.karwowska@gmail.com or via LinkedIn https://www.linkedin.com/in/olga-karwowska/
