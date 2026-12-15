# Multimodal breast cancer research

My part of this study was to explore the patient data and train a classifier on breast ultrasound scans. The [final image model](notebooks/06_questions.ipynb) classified 85.57% of cases correctly overall and identified 71% of malignant cases. Our team also looked at how the results changed when we combined scans with clinical data.

## Notebook guide

- [00. Matching scans to patient records](notebooks/00_dataset_inventory_and_alignment.ipynb)
- [01. Exploring the clinical data](notebooks/01_tabular_data_eda.ipynb)
- [02. Classifying ultrasound images](notebooks/02_image%20classification.ipynb)
- [02. Exploring the scans](notebooks/02_image_data_eda.ipynb)
- [03. What the data showed and how we chose the models](notebooks/03_eda_summary_and_modelling_decisions.ipynb)
- [03. Classification using clinical data](notebooks/03_tabular_classification.ipynb)
- [04. Combining images and clinical data](notebooks/04_fusion_model.ipynb)
- [05. Interpreting model predictions](notebooks/05_explainability.ipynb)
- [05. DenseNet analysis used in the report](notebooks/05_explainability_densenet_report_aligned.ipynb)
- [06. Results and research questions](notebooks/06_questions.ipynb)
- [07. Language model experiments](notebooks/07_llm.ipynb)

The notebooks describe the study without sharing patient records, scans or trained models. The team also checked how much the models relied on the cohort each patient came from. This was a research project with no clinical deployment.

## Running the notebooks

Start with the inventory and check how image identifiers join to patient records. Run both exploratory notebooks before fitting either classifier. The tabular and fusion stages import local `utils` modules from the team workspace. They require those modules and authorised data. Keep images from a patient in one split and compare models on the same eligible patients. Check performance by cohort before interpreting a gain from fusion. The final notebook can write a file marking a model run as skipped. Exclude skipped runs from comparisons.

The example checks `safe_ratio` without opening a patient file. Set the paths to the clinical tables and image folders before running the inventory.

```sh
# In a separate Python environment
python -m pip install jupyterlab -r requirements.txt
python check_example.py
jupyter lab
```

Outputs and execution counts have been cleared. Review the installation cells before using the notebooks with local patient data.
