# IT9002 – Maryam Watheqi (202609309) – how to run

## Files
- `202609309_Task1.ipynb` – intent classification (classical models and RoBERTa)
- `202609309_Task2.ipynb` – entity extraction
- `202609309_LLM.ipynb` – zero-shot and few-shot LLM comparison
- `202609309_Demo.ipynb` (in the GitHub repository) – runs the models on a few sample messages

## Data and saved results
BANKING77 (PolyAI, CC-BY-4.0) is downloaded by the notebooks from
https://github.com/PolyAI-LDN/task-specific-datasets/tree/master/banking_data

My annotations, saved results, figures and trained models are in this public Google Drive folder:
https://drive.google.com/drive/folders/1naDONsJrOEwBac_lNyo3B85A6Jv0W9gE?usp=sharing

## Before running
Copy the `annotation/` and `results/` folders from the link above into your own Google Drive, under
`MyDrive/IT9002_202609309/`. Task 2 needs `annotation/annotation_pool.xlsx`, and the LLM notebook
loads the saved LLM answers from `results/`.

## Running
Use Google Colab with a T4 GPU (Runtime > Change runtime type > T4 GPU), open each notebook,
allow access to Google Drive and choose Runtime > Run all.

1. `202609309_LLM.ipynb` – loads the saved test answers; the small learning-curve experiment runs the LLM again and can take about an hour
2. `202609309_Task1.ipynb` – trains RoBERTa again (a few minutes of GPU time)
3. `202609309_Task2.ipynb` – trains the entity taggers
