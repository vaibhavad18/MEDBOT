# MedBot: Disease prediction via REST API
Predict likely disease from symptoms using Decision Tree, Random Forest, or Naive Bayes.

### Project structure
```
.
├─ api.py                  # FastAPI app (REST endpoints)
├─ ml_constants.py         # Symptom and disease constants, label map
├─ ml_model.py             # Train, load, and predict utilities
├─ train.py                # CLI script to train and persist models
├─ Training.csv            # Training data
├─ Testing.csv             # Test data (optional)
├─ artifacts/              # Saved model artifacts (created after training)
└─ requirements.txt
```

### Setup
1) Create a virtual environment and install dependencies
```
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

2) Train models (saves into `artifacts/`)
```
python train.py --training-csv Training.csv --artifacts-dir artifacts
```

3) Run API
```
uvicorn api:app --host 0.0.0.0 --port 8000
```

### Endpoints
- GET `/health` → `{ "status": "ok" }`
- GET `/symptoms` → `{ "symptoms": [..] }`
- GET `/diseases` → `{ "diseases": [..] }`
- POST `/predict` → body:
```
{
  "symptoms": ["mild_fever", "runny_nose"],
  "model": "random_forest"   // decision_tree | random_forest | naive_bayes
}
```

Response
```
{
  "model": "random_forest",
  "symptoms": ["fever", "runny_nose"],
  "predicted_index": 26,
  "predicted_disease": "Common Cold"
}
```

### Notes
- Ensure you use the exact symptom names returned by `/symptoms`.
- If no artifacts are found, train first using `train.py`.
