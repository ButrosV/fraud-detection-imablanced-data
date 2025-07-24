# Welcome to A Fool Fraud
***

## Task
TODO - What is the problem? And where is the challenge?

## Description
TODO - How have you solved the problem?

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
To run the notebook, use ipython:
```bash
dataset_analysis.ipynb
```
```bash
a_fool_fraud_tradi.ipynb 
```
```bash
a_fool_fraud_data_augmentation.ipynb 
```

To access the jupyter notebook through the webserver:
1. Use the following command:
```bash
jupyter notebook --no-browser
```

2. With the server running, use the following url to access the notebook:
```txt
http://web-XXXXXXXXX.docode.XX.qwasar.io/
```
3. Where replace `XXXXXXXXX` and `XX` with references to your DoCode session.

4. Use password: qwasar

5. Open notebook of interest in jupyter notebook.
6. run all cells sequentially:
    - Make sure to run hepler function random_color(), otherwise graph plotting function may produce errors.

### The Core Team
Pēteris

<span><i>Made at <a href='https://qwasar.io'>Qwasar SV -- Software Engineering School</a></i></span>
<span><img alt='Qwasar SV -- Software Engineering School's Logo' src='https://storage.googleapis.com/qwasar-public/qwasar-logo_50x50.png' width='20px' /></span>
