# Multimodal breast cancer research

I explored the patient data and trained an image classifier on breast ultrasound scans. The [results table](notebooks/06_questions.ipynb) gives the final image model an overall accuracy of 85.57%. It picked up 71% of malignant cases. Our team also compared models using clinical features alone and in combination with the scans.

## Notebook guide

- [00_dataset_inventory_and_alignment](notebooks/00_dataset_inventory_and_alignment.ipynb)
- [01_tabular_data_eda](notebooks/01_tabular_data_eda.ipynb)
- [02_image classification](notebooks/02_image%20classification.ipynb)
- [02_image_data_eda](notebooks/02_image_data_eda.ipynb)
- [03_eda_summary_and_modelling_decisions](notebooks/03_eda_summary_and_modelling_decisions.ipynb)
- [03_tabular_classification](notebooks/03_tabular_classification.ipynb)
- [04_fusion_model](notebooks/04_fusion_model.ipynb)
- [05_explainability](notebooks/05_explainability.ipynb)
- [05_explainability_densenet_report_aligned](notebooks/05_explainability_densenet_report_aligned.ipynb)
- [06_questions](notebooks/06_questions.ipynb)
- [07_llm](notebooks/07_llm.ipynb)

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
