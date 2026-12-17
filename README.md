# Classifying Five Tumor Types from RNA-Seq Data

This project asks how well a logistic regression model can distinguish five tumor types from gene-expression measurements. It compares logistic regression with a baseline that always predicts the most common training label.

## Run the notebook

1. Open `tumor_type_classification.ipynb` in Jupyter Notebook.
2. If necessary, install the dependencies with `%pip install pandas scikit-learn matplotlib` in a notebook cell.
3. Restart the kernel and run all cells. The notebook downloads the data on its first run and reuses the local archive on subsequent runs.

The notebook matches the expression measurements to their labels by sample ID, plots the distribution of tumor types, and evaluates both models on the same stratified test split using macro F1 and a confusion matrix.

## Results

On the 161 held-out samples, logistic regression achieved **0.975 macro F1** and the most-frequent baseline achieved **0.109**. These results come from a single split of the dataset.

## Dataset

Fiorini, S. (2016). *Gene expression cancer RNA-Seq*. UCI Machine Learning Repository. [Dataset and license](https://doi.org/10.24432/C5R88H).
