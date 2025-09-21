NeuroCardio AI is a research prototype exploring how multimodal digital biomarkers (signals from everyday interactions with devices and wearables) can be combined with AI models to monitor neurological and cardiovascular health continuously.

The app looks at:
- Typing dynamics → potential markers for Parkinson’s and cognitive decline.
- Heart rate variability (HRV) from PPG → early detection of atrial fibrillation and autonomic imbalance.
- Eye tracking → saccadic latency & fixation metrics for neurodegeneration.
- Speech analysis → prosody and acoustic features linked to depression & Alzheimer’s.
- Fusion engine → integrates multiple weak signals into a **NeuroCardio Index** (0–100).

Disclaimer: This is a prototype using synthetic data. It is not a medical device, not clinically validated, and must not be used for diagnosis or treatment. Clinical validation with real-world datasets and regulatory approval are required before deployment. This software is for research and educational demonstration only. It is not intended for medical use, is not FDA/MHRA/CE approved, and must not be used for clinical decision-making

Features
- Streamlit-based interactive demo app.
- Synthetic datasets for typing and heart rate signals.
- Pre-trained demo ML models:
  - `IsolationForest` for typing anomaly detection.
  - `RandomForestClassifier` for arrhythmia detection.
- Example outputs:
  - Daily NeuroCardio Index.
  - Alerts with basic explainability (eg. “typing slowed 25% vs baseline”).
- Downloadable project package for local runs.

This project builds on published work in:
- Digital biomarkers of neurological and cardiological disease [Diotaiuti 2025; Pereira 2020; Semigran 2015].
- Keystroke dynamics for Parkinson’s [Tripathi 2022; Tat 2025].
- PPG & HRV for atrial fibrillation [Perez 2019 (Apple Heart Study); Gill 2022].
- Speech & eye-tracking biomarkers [Noto 2024; Oh 2025].
- Symptom checker evaluation [Wallace 2022; Riboli-Sasco 2023].

Next Steps:
- Replace synthetic data with real-world datasets (e.g., PhysioNet ECG, keystroke biomarker studies).
- Extend to voice and eye-tracking modules.
- Implement federated learning for privacy-preserving model improvement.
- Conduct clinical validation studies across diverse populations.
- Explore regulatory approval (SaMD) pathways.
