# HABITA — Personalized Urban Housing Recommendation & Location Intelligence Platform

> **"Find a place that fits your life."**

HABITA is a data science-powered personalized housing and location intelligence platform built for Bangalore (Bengaluru), India. Unlike static real-estate portals that present uniform listings to every user regardless of lifestyle or commute context, HABITA dynamically ranks neighbourhoods based on a user's workplace hub, monthly salary, rent budget, commute tolerance, and personalized preference weights.

---

## 📌 Deployment Readiness Status

> **Deployment-ready and locally verified; public deployment not performed in this phase.**

---

## 💡 Problem & Solution

### The Problem
Finding housing in Bangalore is a complex multi-variable trade-off. Rent prices vary drastically across zones, while extreme traffic congestion turns short physical distances into grueling daily commutes. Traditional real-estate platforms require manual filtering across individual listings without evaluating commute accessibility, salary health, living expenses, or relative neighbourhood trade-offs.

### The Solution
HABITA combines spatial feature engineering, multi-criteria preference optimization, monthly cost analysis, transparent explainability, and Machine Learning enhancement into an end-to-end web platform:
1. **Personalized Scoring Engine**: Deterministic weighted scoring for Affordability, Commute Proximity, and Metro Accessibility.
2. **Monthly Living Cost Engine**: Evaluates rent-to-salary ratios, remaining salary, budget health, and extra rent per km saved.
3. **Commute & Metro Intelligence**: Evaluates road distance burdens across 7 primary tech workplace hubs and 13 Namma Metro platform stations.
4. **Transparent Explanation Layer**: Generates human-readable breakdowns explaining *why* a neighbourhood was recommended, including pros, trade-offs, and limit warnings.
5. **Assistive ML Enhancement Layer**: Provides regression-based rent and commute distance estimation alongside KMeans unsupervised locality clustering.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    User([User / Browser]) <--> ReactApp[React 18 + Vite + TypeScript Frontend]
    ReactApp <-->|REST API| FastAPI[FastAPI ASGI Backend]
    
    subgraph Core Engines & Intelligence Layer
        FastAPI --> RecEngine[ Recommendation Engine]
        FastAPI --> CostEngine[ Monthly Cost Analyzer]
        FastAPI --> CommuteEngine[ Commute Analyzer]
        FastAPI --> ExpEngine[ Explanation Generator]
        FastAPI --> MLPredictor[ ML Predictor Service]
    end
    
    subgraph Data & Persistence Layer
        FastAPI <--> Postgres[(PostgreSQL Database)]
        RecEngine <--> CleanCSV[(bangalore_neighbourhoods_clean.csv)]
        MLPredictor <--> JoblibModels[("models/*.joblib & model_metadata.json")]
    end
```

---

## 🔑 Key Features

- **Personalized Neighbourhood Recommendations**: Multi-tier priority ranking enforcing budget and commute limits.
- **Affordability & Cost Burden Analysis**: Computes disposable salary, cost burden status (`LOWER_BURDEN`, `MODERATE_BURDEN`, `HIGH_BURDEN`, `DEFICIT`), and budget surplus/deficit.
- **Commute & Metro Proximity**: Evaluates workplace accessibility across 7 tech hubs and Namma Metro stations.
- **Explainable Recommendations Engine**: Derives transparent score contributions, key advantages (pros), trade-offs (cons), and pairwise locality comparisons.
- **Machine Learning Enhancement**:
  - **Rent Estimation**: *HistGradientBoostingRegressor* ($\text{MAE} = \text{₹}2,019.35, R^2 = 0.9448$).
  - **Commute Distance Estimation**: *HistGradientBoostingRegressor* ($\text{MAE} = 2.10\text{ km}, R^2 = 0.8354$).
  - **Neighbourhood Clustering**: Unsupervised *KMeans* ($K=5, \text{Silhouette Score} = 0.3003$) profiling localities into 5 distinct categories.
- **Interactive Spatial Map**: Leaflet geospatial visualization with custom markers and cluster indicators.

---

## 📊 Data Provenance & Classifications

Every feature in HABITA is explicitly classified in [`data/provenance_metadata.json`](file:///c:/Users/DELL/HABITA/data/provenance_metadata.json) and mirrored in the PostgreSQL database:

| Feature / Field | Classification | Exact Data Source | Collection & Transformation Methodology | Documented Limitations |
| :--- | :--- | :--- | :--- | :--- |
| **`neighbourhood`, `zone`** | `curated reference data` | Survey of India / BBMP Locality Name Register | Locality standardization across 6 major regional corridors | Reflects recognized Bangalore urban areas. |
| **`latitude`, `longitude`** | `directly sourced` | OpenStreetMap Nominatim API | Live API centroid search queries (Collection Date: 2026-09-15; ODbL) | Represents geographic locality center points. |
| **`rent_shared_median`, `rent_1bhk_median`, `rent_2bhk_median`, `rent_3bhk_median`** | `estimated` | Area Rental Benchmark Estimates (NoBroker, 99acres summary trends) | Locality baseline median rent compilation in INR/month per BHK | **Labeled as: "Benchmark Estimate — not live market rent"**. |
| **`dist_to_<hub>_km`** | `derived from sourced data` | Derived from OSM locality coordinates to 7 tech hub coordinates | Haversine Great-Circle distance $\times$ 1.35 urban grid detour multiplier | **Labeled as: "Estimated Road Distance"**. No live traffic routing. |
| **`nearest_metro_station`, `dist_to_metro_km`** | `derived from sourced data` | BMRCL Namma Metro Network Metadata | Nearest-neighbor spatial search over 13 BMRCL platform coordinates | Distance to platform coordinates (no live train tracking). |

---

## ⚠️ Analytical Disclaimers & System Limitations

1. **Rent Benchmarks**: Rent data represents area-level baseline medians, **not live property listing feeds**.
2. **Commute Distances**: Distances represent estimated road grid distances ($\text{Haversine} \times 1.35$), **not live traffic travel times**.
3. **No Safety / POI Counts in V1**: Safety indicators and amenity POI counts were excluded from V1 due to public dataset availability limits.
4. **Machine Learning Scope**: ML models provide statistical neighbourhood-level estimations based on 55 benchmark localities. They do not evaluate out-of-fold unseen geographic cities.

---

## 🛠️ Tech Stack

- **Backend & Data Processing**: Python 3.11+, FastAPI, Uvicorn, Pandas, NumPy, scikit-learn, joblib, SQLAlchemy, psycopg2
- **Database**: PostgreSQL 16
- **Frontend**: React 18, TypeScript, Vite, TailwindCSS, Lucide Icons, Leaflet / React-Leaflet
- **Containerization & Testing**: Docker, Docker Compose, Pytest

---

## 🚀 Installation & Local Setup

### 1. Prerequisites
- Python 3.11+
- Node.js 18+ and npm
- PostgreSQL (or Docker)

### 2. Environment Setup
Clone repository and set up virtual environment:
```bash
git clone https://github.com/user/habita.git
cd habita
python -m venv venv
# On Windows:
venv\Scripts\activate
# On Linux/macOS:
source venv/bin/activate

pip install -r requirements.txt
```

Copy environment template:
```bash
cp .env.example .env
```

### 3. Database Initialization & Seeding
Initialize PostgreSQL schema and populate 55 authentic Bangalore neighbourhood records:
```bash
python database/seed.py
```

### 4. Machine Learning Model Training
Train regression and clustering models and generate model metadata:
```bash
python -m src.ml.trainer
```

### 5. Start Backend API
```bash
uvicorn src.api.main:app --host 0.0.0.0 --port 8000 --reload
```
Interactive API documentation available at: `http://localhost:8000/docs`

### 6. Start Frontend Application
In a separate terminal:
```bash
cd frontend
npm install
npm run dev
```
Open `http://localhost:5173` in your browser.

---

## 🧪 Automated Testing & Production Build

### Automated Test Suite (162 / 162 PASSED)
Run the complete backend test suite:
```bash
pytest tests/
```

### Production Frontend Build
```bash
cd frontend
npm run build
```

---

## 🐳 Docker Deployment (Optional Reproducible Containerization)

To spin up PostgreSQL and FastAPI using Docker Compose:
```bash
docker-compose up --build
```
- Backend API: `http://localhost:8000`
- PostgreSQL: `localhost:5432`

---

## 🎬 Recruiter & Interviewer Demo Workflow

1. **Landing Page**: Navigate to `http://localhost:5173/` and click **"Find Your Match"**.
2. **Preference Setup**:
   - Select Workplace Hub (e.g., **ITPL Whitefield**).
   - Enter Monthly Salary (e.g., **₹95,000**) and Rent Budget (e.g., **₹28,000**).
   - Select Rental Type (e.g., **2BHK**).
   - Set Maximum Acceptable Commute (e.g., **15 km**).
   - Adjust Priority Sliders (Affordability vs Commute vs Metro).
3. **Recommendations Grid & Map**: Click **"Discover Matches"** to inspect ranked localities sorted by personalized match score.
4. **Locality Deep-Dive**: Click on a neighbourhood (e.g., **Whitefield** or **Indiranagar**) to open its Detail Page:
   - View personalized match score breakdown (Affordability, Commute, Metro).
   - Inspect **Phase 11 ML Insights**: ML estimated rent vs benchmark, ML estimated commute vs baseline, and KMeans cluster profile.
   - Read structured advantages (pros), trade-offs (cons), and data honesty disclaimers.
5. **Neighbourhood Pairwise Comparison**: Click **"Compare"** on two localities to view side-by-side rent, distance, remaining salary, and trade-off metrics.
