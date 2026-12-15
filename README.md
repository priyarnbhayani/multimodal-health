# Multimodal breast cancer research

This team study compares ultrasound image classification, clinical features and multimodal fusion. My work focused on exploratory analysis and image classification. The team investigated sensitivity to the Cohort variable. This is a research exercise with no clinical deployment.

## Notebook guide

Open these files in Jupyter. Saved cell outputs and execution metadata have been cleared. Review data paths, model downloads and API calls before running.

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

This source selection excludes the original data, credentials and model weights. Some experiments require additional local inputs.

## Running the notebooks

Start with the inventory and check how image identifiers join to patient records. Run both exploratory notebooks before fitting either classifier. The tabular and fusion stages import local `utils` modules from the team workspace. They require those modules and authorised data. Keep images from a patient in one split and compare models on the same eligible patients. Check performance by cohort before interpreting a gain from fusion. The final notebook can write a file marking a model run as skipped. Exclude skipped runs from comparisons.

Use a separate environment for this project. Install the main packages with `python -m pip install jupyterlab -r requirements.txt`. Run `python check_example.py` to check `safe_ratio` on small inputs without loading a model or reading the study data. Open the notebooks with `jupyter lab`. Check any installation cells against your hardware before running them.
