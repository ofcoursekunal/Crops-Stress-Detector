# 🌍 CropOrbit — Stress-Vision Crop Intelligence
## 🚀 Overview

CropOrbit is a satellite-powered crop stress monitoring system that detects early-stage crop stress using multispectral and thermal satellite data.

The system integrates:

🌿 Vegetation Health (NDVI)

🌊 Moisture Stress (NDWI)

🌡 Thermal Stress (Landsat Infrared)

🧠 Combined Physiological Stress Index

🗺 Field-level Heatmap Visualization

📊 Comparative Field Analysis

It is designed to support early crop stress detection aligned with SDG 2 – Zero Hunger.

## 🎯 Problem Statement

Traditional vegetation indices like NDVI detect stress only after visible crop degradation (yellowing). By that stage, yield loss may already occur.

CropOrbit addresses this by integrating:

Moisture anomalies

Canopy temperature rise

Vegetation health decline

to detect pre-visual stress signals.

## 🛰 Data Sources
Sentinel-2 Surface Reflectance (Harmonized)

Dataset:

COPERNICUS/S2_SR_HARMONIZED

Used Bands:

B4 – Red

B8 – Near Infrared (NIR)

B11 – Shortwave Infrared (SWIR)

Resolution:

10 meters

## Landsat 8 Collection 2 (Thermal)

Dataset:

LANDSAT/LC08/C02/T1_L2

Used Band:

ST_B10 – Surface Temperature

Resolution:

30 meters

## 📊 Indices Used
1️⃣ NDVI (Vegetation Health)

Formula:

NDVI = (NIR - Red) / (NIR + Red)

Measures chlorophyll density and greenness.

2️⃣ NDWI (Moisture Index)

NDWI = (NIR - SWIR) / (NIR + SWIR)

Measures water content inside plant leaves.

3️⃣ Thermal Stress

Derived from Landsat surface temperature band.

Higher canopy temperature indicates water or heat stress.

## 🧠 Combined Stress Index

Weighted integration:

NDVI Stress – 40%

Thermal Stress – 30%

Moisture Stress – 30%

Outputs:

Combined Stress %

Risk Level (Low / Moderate / High)

Stress Cause Classification

## 🗺 Features

Draw custom fields on map

Real-time satellite analysis

Field-level thermal heatmap

NDVI time-series trend (30 days)

Multi-field comparison dashboard

PDF stress report generation

Stress cause classification

## 🏗 Architecture
Frontend

React

Leaflet

Recharts

Tailwind CSS

Backend

FastAPI

Google Earth Engine

Python

Processing Flow

User draws field polygon

Polygon sent to backend

Earth Engine retrieves satellite data

NDVI, NDWI, Thermal computed

Stress indices calculated

Heatmap tile generated

JSON returned to frontend

Dashboard renders analytics

🔬 Scientific Basis

Healthy vegetation:

Absorbs Red light

Reflects Near Infrared

Water-stressed vegetation:

Shows reduced NDWI

Increased canopy temperature

Thermal rise often precedes visible chlorophyll degradation.

This enables early-stage stress detection.

## ⚙ Installation
1️⃣ Clone Repository
git clone https://github.com/RohitMore481/ENIGMA_2.0_TEAM_ABHIMANYU
cd CropOrbit
2️⃣ Backend Setup

Create virtual environment:

python -m venv venv
venv\Scripts\activate

Install dependencies:

pip install -r requirements.txt

Authenticate Earth Engine:

earthengine authenticate

Run server:

uvicorn main:app --reload
3️⃣ Frontend Setup
cd frontend
npm install
npm run dev

## 📈 Scalability Notes

Currently:

Synchronous Earth Engine queries

On-demand computation

No caching layer

Future scalability enhancements:

Async job queue

Result caching

Tile precomputation

User authentication

Historical database storage

## 🚧 Limitations

NDVI saturation in dense crops

Multispectral resolution limits biochemical detection

Cloud filtering dependency

Not crop-type specific yet

No ground-truth validation dataset integrated

## 🔮 Future Enhancements

Nutrient deficiency modeling

Crop growth stage detection

Drought severity indexing

Hyperspectral integration (future)

AI-based anomaly detection

Automated irrigation advisory

## 📜 License

MIT License

## 👨‍💻 Author

Rohit More
Krunal Patre 
Hitanshu Meshram
Daksh Nimkar

CropOrbit – Satellite Crop Intelligence System