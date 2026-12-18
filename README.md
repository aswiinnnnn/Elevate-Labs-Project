# Plant Disease Detection

Classifies plant diseases from leaf images with a CNN trained on the PlantVillage dataset (tomato, potato, corn and more), with a Streamlit app for predictions.

## Files

- `Plant_Disease_Detection.ipynb` – data preparation, training and evaluation
- `plant_disease_model.h5` – trained model
- `main_app.py` – Streamlit app: upload a leaf image, get the predicted disease
- `Plant_Disease_Detection_Report.md` / `Project Report.pdf` – project report
- `Test Images/`, `Test Video.mp4` – samples and a demo

## Run

```bash
pip install -r requirements.txt
streamlit run main_app.py
```
