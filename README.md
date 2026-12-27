<p align="center">
  <img src="images/banner.svg" alt="ColabRNN: traffic volume regression with TensorFlow. Shooting stars land on a curve of the average traffic volume for each hour of the day, which peaks at 4 PM." width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-000000?style=for-the-badge&amp;logo=python&amp;logoColor=9fd8ff" alt="Python">
  <img src="https://img.shields.io/badge/TensorFlow-000000?style=for-the-badge&amp;logo=tensorflow&amp;logoColor=9fd8ff" alt="TensorFlow">
  <img src="https://img.shields.io/badge/scikit--learn-000000?style=for-the-badge&amp;logo=scikitlearn&amp;logoColor=9fd8ff" alt="scikit-learn">
  <img src="https://img.shields.io/badge/pandas-000000?style=for-the-badge&amp;logo=pandas&amp;logoColor=9fd8ff" alt="pandas">
  <img src="https://img.shields.io/badge/Matplotlib-000000?style=for-the-badge" alt="Matplotlib">
  <img src="https://img.shields.io/badge/Google%20Colab-000000?style=for-the-badge&amp;logo=googlecolab&amp;logoColor=9fd8ff" alt="Google Colab">
</p>

This project uses a recurrent neural network (RNN) to predict how many vehicles pass on a highway in an hour. It is a regression model, built with TensorFlow 2.17.0 and trained on the Metro Interstate Traffic Volume dataset.

It was inspired by part 3 of the Deep Learning A-Z 2024 course on Udemy.

<p align="center">
  <img src="images/streak.svg" alt="" width="100%">
</p>

## Outline

- [RNNFinal.ipynb](RNNFinal.ipynb): the notebook, with its output
- [metro+interstate+traffic+volume.zip](metro+interstate+traffic+volume.zip): a copy of the dataset

## The dataset

The dataset has 48,204 hourly observations of the traffic on Interstate 94 between Minneapolis and St Paul, from 2012 to 2018. It has 8 features and 1 target, the traffic volume.

| Name | Role | Type | Unit |
| --- | --- | --- | --- |
| holiday | Feature | Categorical | |
| temp | Feature | Continuous | Kelvin |
| rain_1h | Feature | Continuous | mm |
| snow_1h | Feature | Continuous | mm |
| clouds_all | Feature | Integer | % |
| weather_main | Feature | Categorical | |
| weather_description | Feature | Categorical | |
| date_time | Feature | Date | |
| traffic_volume | Target | Integer | |

The banner above shows the average traffic volume for each hour of the day.

## The model

- **Preparing the data:** the hour is taken from `date_time`, the text columns are turned into numbers, and every feature is normalized
- **Splitting the data:** 80% for training and 20% for testing
- **Layers:** four `SimpleRNN` layers with 100, 50, 25 and 10 units, then a `Dense` layer with 1 unit
- **Training:** 50 epochs with the Adam optimizer, using the mean squared error (MSE) as the loss

## Results

The MSE on the test data is 870,369.5, which is an error of about 933 vehicles per hour (RMSE).

The notebook also plots the real values against the predicted ones, and the training and validation loss.

## Running the code

The notebook downloads the dataset itself, so it only needs to be opened and run in Google Colab.

<a href="https://colab.research.google.com/github/chibbk/ColabRNN/blob/main/RNNFinal.ipynb"><img src="https://img.shields.io/badge/Open%20in%20Colab-9fd8ff?style=for-the-badge" alt="Open in Colab"></a>

## Reference

Hogue, J. (2019). Metro Interstate Traffic Volume [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5X60B

<p align="center">
  <img src="images/meteor-shower.svg" alt="Shooting stars fall towards the horizon and burn up in a thin blue atmosphere" width="100%">
</p>
