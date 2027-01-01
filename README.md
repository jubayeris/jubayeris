# Hi, I'm Islam Md Jubayer

Final-year B.Sc. student in **Artificial Intelligence & Big Data** at **Woosong University** (Daejeon, South Korea). Focused on reproducible ML, computer vision, explainable AI, and reinforcement learning.

- **Target Roles:** M.Sc. in AI / Computer Science (2027) · Junior ML / AI Engineer · Data Science Intern
- **Contact:** [isjubayer5@gmail.com](mailto:isjubayer5@gmail.com)

---

## Flagship Projects

| Project | Domain | Stack | Verified Highlights |
| :--- | :--- | :--- | :--- |
| [**clincal-ai**](https://github.com/jubayeris/clincal-ai) | Clinical ML & Calibration | Python, scikit-learn, XGBoost, Fairlearn, SHAP, Streamlit, pytest | Reproducible benchmark on UCI CDC Diabetes Health Indicators (ID 891, `n = 253,680`) with zero-overlap 70/15/15 splits; XGBoost ROC-AUC `0.82863` vs. Logistic Regression `0.82087`, 5-fold OOF Isotonic calibration (ECE `0.00518 → 0.00232`), subgroup fairness & MCAR missingness audits, 6-page dashboard, and CI tests. |
| [**plant-disease-gradcam**](https://github.com/jubayeris/plant-disease-gradcam) | Explainable Computer Vision | PyTorch, MobileNetV2, Grad-CAM, Streamlit, pytest | Transfer-learned MobileNetV2 (`3,843` trainable params) on 2,152 PlantVillage Potato leaf images with zero-overlap 70/15/15 splits; **97.52% unseen test accuracy** (`0.96` macro F1), frozen-backbone-safe Grad-CAM engine, Streamlit app, and offline unit tests. |
| [**CrossSim-Drive**](https://github.com/jubayeris/CrossSim-Drive) | Autonomous Driving & RL | Python, PyTorch, BC, PPO, MetaDrive, CARLA 0.9.16 | Cross-simulator RL & safety validation framework with a unified 36-dim observation contract (ego kinematics, 12-sector LiDAR, TTC-tracked objects); BC warm-start (50 demos / 26,721 transitions) + 100k-step PPO in MetaDrive (**80% val arrival**, **82.7% route completion**, **60% unseen-seed arrival** at `d=0.10`) with a right-handed CARLA 0.9.16 zero-shot adapter. |
| [**KidneyStone-AI-2.0**](https://github.com/jubayeris/KidneyStone-AI-2.0) | Medical Imaging (CT) & XAI | Python 3.11, PyTorch, pydicom, Streamlit, Plotly, Docker | Leakage-free binary CT classification platform across 3,364 original slices (201 de-identified patients; Union-Find patient + SHA-256/pHash splitting; 35,457 pre-augmented files quarantined); 5 independent CNN architectures, Wilson/bootstrap 95% CIs, ECE calibration, Grad-CAM + Mahalanobis OOD, DICOM PHI stripping, 10-page dashboard, and **189 automated tests** *(model training pending)*. |
| [**AI-Object-Detection-and-Direction-Tracking**](https://github.com/jubayeris/AI-Object-Detection-and-Direction-Tracking) | Real-Time Multi-Object Tracking | Python 3.11, PyTorch (CUDA FP16), YOLO11, ByteTrack, OpenCV, Streamlit | Offline GPU-accelerated detection + custom 8-state Kalman ByteTrack + 8-way movement direction classification + deduplicated virtual counting lines; **38.8–40.7 FPS** end-to-end on RTX 4050 FP16 (`~54 MB` peak VRAM) with CPU fallback, 5-page dark analytics dashboard, and **118 automated tests**. |
| [**global-seismic-risk-forecast**](https://github.com/jubayeris/global-seismic-risk-forecast) | Spatiotemporal ML & Geospatial | Python, scikit-learn (HistGradientBoosting), SciPy, Pandas, USGS API, Globe.gl | Spatiotemporal M5.5+ seismic risk pipeline on USGS records (1990–2025) over a 2°×2° global grid (`16,200` cells) with 250 km & 700 km spherical Gaussian kernel features, temporal holdout evaluation (`2000–2014` train → `2018–2025` test, Top-5% capture vs. historical baseline), and an interactive 3D Globe.gl viewer. |

---

## Technical Focus & Engineering Principles

- **Machine Learning & Deep Learning:** PyTorch, Torchvision, Ultralytics YOLO11, scikit-learn, Behavior Cloning, PPO
- **Explainability & Rigorous Evaluation:** Frozen-backbone Grad-CAM, patient-level & duplicate-aware anti-leakage splits, bootstrap/Wilson CIs, probability calibration (ECE), Mahalanobis OOD detection
- **Systems, MLOps & Visualization:** Python 3.11/3.12, Streamlit, Plotly, OpenCV, Docker, pytest, Git/GitHub Actions, Azure

---

## Certifications

- **Microsoft Certified: Azure Fundamentals** (`AZ-900`)
- **Microsoft Certified: Azure Administrator Associate** (`AZ-104`)
- **Microsoft Certified: Security Operations Analyst Associate** (`SC-200`)
