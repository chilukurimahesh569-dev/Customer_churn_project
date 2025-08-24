# End-to-End Churn Pipeline (Data Management)

**Strictly implements Assignment Help – Step 1 (Directory 2)** with two API-based ingestions (Kaggle & Hugging Face), plus full pipeline from ingestion through orchestration.

## How to Run (offline-friendly)
```bash
pip install -r requirements.txt
python 10_Orchestration/flow.py
```
Artifacts will appear under `reports/`, `data_lake/`, `models/`, and `warehouse.sqlite`.

See `docs/Pipeline_Design.md` and `1_Problem_Formulation/Problem_Formulation.md` for details.
