# Deployment & GitHub Submission Guide

## 1. Local Execution & Verification
```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. (Optional) Re-run the data cleaning pipeline
python -m src.data_cleaning

# 3. Run the end-to-end validation & Streamlit AppTest suite
python tests/test_analytics_and_dashboard.py

# 4. Launch the interactive dashboard
streamlit run app.py
```

---

## 2. GitHub Repository Setup
Run the following commands from `d:\ApexPlanet-Task-3` (after creating an empty repository on GitHub):
```bash
git init
git add .
git commit -m "Complete ApexPlanet Task 3: Deep-Dive Analytics & Interactive BI Dashboard"
git branch -M main
git remote add origin https://github.com/<your-username>/ApexPlanet-Task-3.git
git push -u origin main
```

---

## 3. Deploying Live on Streamlit Community Cloud
1. Push your repository to GitHub (`main` branch).
2. Visit [https://share.streamlit.io](https://share.streamlit.io) and sign in with GitHub.
3. Click **New app** and configure:
   - **Repository:** `<your-username>/ApexPlanet-Task-3`
   - **Branch:** `main`
   - **Main file path:** `app.py`
4. Click **Deploy**.
   - Note: `src/dashboard_ui.py` automatically reads `data/processed/cleaned_dataset.csv` and falls back to running `src/data_cleaning.py` against `ApexPlanet_DataAnalytics_Dataset (4).xlsx` if needed.
