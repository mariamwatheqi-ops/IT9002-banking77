# IT9002 – Maryam Watheqi (202609309) – how to run

Notebooks: `202609309_Task1.ipynb`, `202609309_Task2.ipynb`, `202609309_LLM.ipynb`
Folders: `annotation/` (Task 2 data, not in this package: download it with the link in `DATASET_URL.txt` and put `annotation_guidelines.md` beside it), `results/` (saved results), `figures/` (created by the notebooks)

Run in Google Colab with a T4 GPU (Runtime > Change runtime type > T4 GPU). Upload the three notebooks and the folders to the same place (Colab files, or Google Drive `MyDrive/IT9002`). In each notebook choose Runtime > Run all.

Order:
1. `202609309_LLM.ipynb`  (loads the saved LLM answers from `results/`; it also needs the prediction files in `results/` from the GitHub repository)
2. `202609309_Task1.ipynb`  (about 10 minutes; it loads the saved RoBERTa result)
3. `202609309_Task2.ipynb`  (needs my corrected `annotation/annotation_pool.xlsx`; about 10 minutes on a T4)

Data: BANKING77 (PolyAI), CC-BY-4.0, downloaded by the notebooks from
https://github.com/PolyAI-LDN/task-specific-datasets/tree/master/banking_data
