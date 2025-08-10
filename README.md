# Welcome to A Fool Fraud
***

## Task
Enhance the classification performance in credit card fraud detection by utilizing cutting-edge data augmentation techniques. The primary objective is to address the challenges posed by imbalanced datasets, where fraudulent transactions are significantly outnumbered by genuine ones, leading to biased model predictions and reduced accuracy.

## Description
The proposed methodology includes data collection, preprocessing, and exploration of state-of-the-art data augmentation techniques.
A variety of machine learning algorithms will be evaluated. The models will be trained on both the original imbalanced dataset and the augmented dataset, with performance evaluation using accuracy, precision, recall, F1 score, and area under the ROC curve.

The project is divided int three main blocks:
1. An analysis and preprocessing of the dataset (`notebooks/dataset_analysis.ipynb`):
    - Conduct Exploratory Data Analysis of source data (Get data, EDA).
    - Prepare data for use in prediction models (preprocess and split data, feature engineering).
    - Data preparation has different logic depending on whether downstream tree based or linear models are used.
2. Model performance assessment without input data augmentation (`notebooks/a_fool_fraud_tradi.ipynb`)
    - Evaluate performances of Logistic Regression, Random Forest, SVM, and XBGoost models on imbalanced dataset. 
3. Model performance assessment with input data augmentationA prediction model (`notebooks/a_fool_fraud_data_augmentation.ipynb`).
    - Apply SMOTE, ADASYN, and GAN augmentation to the dataset.
    - Evaluate performances of Logistic Regression, Random Forest, SVM, and XBGoost models on augmented datasets.

Project has the following file structure:
```bash
.
│   .gitignore
│   README.md
│   requirements.txt
│
├───data
│       creditcard.csv
│       eng_basic.csv
│       prepr_basic.csv
│       test_eng_linear.csv
│       test_idx.csv
│       traditional_model_evaluation.csv
│       train_eng_linear.csv
│       train_idx.csv
│       train_prepr_linear.csv
│
├───models
│       ADASYN_RandomForest_eng.pkl
│       ADASYN_XGBoost.pkl
│       CTGAN_RandomForest_eng.pkl
│       CTGAN_XGBoost.pkl
│       eng_rf_tradi.pkl
│       SMOTE_RandomForest_eng.pkl
│       SMOTE_XGBoost.pkl
│       XGB_tradi.pkl
│
├───notebooks
│       a_fool_fraud_data_augmentation.ipynb
│       a_fool_fraud_tradi.ipynb
│       dataset_analysis.ipynb
│
└───visualizations
        bic_aic_for_GMM_ncomp_sel.png
        [...]
        V_main_descriptive.png
```


## Installation
1. 1. Clone entire project: 
```bash
git clone git@git.us.qwasar.io:a_fool_fraud_184882_ns48dc/a_fool_fraud.git
```
1. 2. Alternatively: download `dataset_analysis.ipynb`, `a_fool_fraud_tradi.ipynb` and `a_fool_fraud_data_augmentation.ipynb` and `requirements.txt` file or

2. 1. Import project dependencies/required python libraries (pip install, if necessary):
```bash
pip install -r requirements.txt
```
- If you run into cache memory issues, especially when installing in DoCode environment, install PyTorch first: 
```bash
pip install --no-cache-dir torch==1.10.1
```
and then run `requirements.txt` installations.

2. 2. Alternatively: install required python packages separately:
Core tools
- pandas
- numpy 
- matplotlib
- seaborn
- scikit-learn
- imbalanced-learn
- ctgan
- jupyter
- ipykernel
- xgboost

Python version:
- python_version <= 3.6.15

## Usage
- Running notebooks will create new folders and save files in your project directory according to project structure above. In total project may take up to 650 MB of disc space.
- Subsequent `a_fool_fraud_tradi.ipynb` and `a_fool_fraud_data_augmentation.ipynb` will fail unless `dataset_analysis.ipynb` is run at least once before thus creating necessary `data` folder files.
- **Warning** running notebooks may take considerable processing time due to the complex visualizations, data processing and model training. Especially the `a_fool_fraud_data_augmentation.ipynb` run may exceed an hour due fitting multiple augmentation calculations and training 12 models on 400k+ row dataset. 
- **Warning** it is very likely that notebooks will not run in Docode Jupyter notebook environment. Kernel crushes even when modest Gausian Mixture feature engineering is applied on 10% subset of data. Likely due to memory limits. Please run project locally or with reliable  cloud-based Jupyter notebook environment  (eg Google Colab or Kaggle). 

To access the jupyter notebook through the webserver:
1. Use the following command:
```bash
jupyter notebook --no-browser
```
1.1. or preferably run jupyter notebook from project root locally withj your python environment activated:
```bash
jupyter notebook
```
If this approach is used, jump next to step 5. 
2. With the server running, use the following url to access the notebook:
```txt
http://web-XXXXXXXXX.docode.XX.qwasar.io/
```
3. Where replace `XXXXXXXXX` and `XX` with references to your DoCode session.

4. Use password: qwasar

5. Open notebook of interest in jupyter notebook.
6. run all cells sequentially:
    - Make sure to run helper function random_color(), otherwise graph plotting function may produce errors.

7. Clean up your directory from visualizations, data and model files (notebooks will remain). Run from project root:
    - Linux/macOS:
    ```bash
    rm -rf data models visualizations
    ```
    - Windows PowerShell:
    ```bash
    Remove-Item -Recurse -Force data, models, visualizations
    ```

### The Core Team
Pēteris

<span><i>Made at <a href='https://qwasar.io'>Qwasar SV -- Software Engineering School</a></i></span>
<span><img alt='Qwasar SV -- Software Engineering School's Logo' src='https://storage.googleapis.com/qwasar-public/qwasar-logo_50x50.png' width='20px' /></span>
