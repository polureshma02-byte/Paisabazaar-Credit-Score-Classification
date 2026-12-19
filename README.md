# Paisabazaar – Credit Score Classification Using Machine Learning

## Project overview
This project explores customer financial and credit-related attributes and builds supervised machine-learning models to classify the `Credit_Score` target into **Poor**, **Standard**, and **Good** categories. It is a credit-score classification project; the supplied dataset does not contain a fraud label, so the model should not be described as a direct fraud detector.

## Repository contents
- `notebooks/Paisabazaar_Credit_Score_Classification.ipynb` – main Google Colab/Jupyter notebook.
- `data/dataset-2.csv` – input dataset used by the notebook.
- `presentation/Paisabazaar_Project_Presentation.pptx` – project presentation.
- `requirements.txt` – Python dependencies.

## Run the notebook in Google Colab
1. Upload this repository to GitHub.
2. Open the notebook in Google Colab using **File → Open notebook → GitHub**, or upload the `.ipynb` file directly.
3. When the notebook reaches the dataset upload cell, upload `data/dataset-2.csv` from this repository.
4. Select **Runtime → Run all** and wait for every cell to finish.
5. Confirm that there are no errors and review the generated charts, model metrics, and feature-importance output.

The notebook also saves a trained model as `best_credit_score_model.joblib` and exports a cleaned dataset as `updated_dataset.csv` when those cells run. These generated files are not included in this source package; regenerate them by running the notebook.

## Run locally
Create and activate a virtual environment, then install dependencies:

```bash
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

Open the notebook and run it from the repository root. The notebook's upload cell uses Google Colab's `google.colab.files` API; when running outside Colab, replace that upload cell with a local file path such as `data/dataset-2.csv`.

## Notes
- Do not commit API keys, credentials, or private customer data.
- Confirm that you have permission to publish the dataset and presentation before making the GitHub repository public.
- The model is an academic demonstration, not a production lending decision system. Validate fairness, data quality, regulatory requirements, and performance on representative data before any real-world use.
