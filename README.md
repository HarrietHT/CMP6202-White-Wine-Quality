# White Wine Quality Prediction

This is my CMP6202 AI and Machine Learning coursework. I used linear regression and random forest to predict white wine quality from chemical measurements.

## How to run the code

**IMPORTANT Note:** The notebook WILL take several minutes to run, particularly during hyperparameter tuning. This is because GridSearchCV tests 15 different random forest configurations using five-fold cross-validation, resulting in 75 model fits.

1. Download the `.ipynb` and `winequality-white.csv` files from this repository.
2. Open [Google Colab](https://colab.research.google.com/) and upload the `.ipynb` file.
3. Click the folder icon on the left and upload `winequality-white.csv` into the main folder (`/content`). Keep its filename exactly the same.
4. Click **Runtime > Run all** to run the code. The model tuning may take a few minutes.

## Requirements

Python with pandas, matplotlib, seaborn and scikit-learn. These are normally already installed in Google Colab. If any are missing, run `!pip install pandas matplotlib seaborn scikit-learn` in a code cell before running the notebook.

## Dataset

The dataset is from [UCI Wine Quality (Cortez et al., 2009)](https://archive.ics.uci.edu/dataset/186/wine+quality) and uses the [CC BY 4.0 licence](https://creativecommons.org/licenses/by/4.0/).

The code was developed using university lab materials and help from ChatGPT, which also helped write this README.
