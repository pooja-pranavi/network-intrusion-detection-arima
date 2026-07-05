# Network Intrusion Detection using ARIMA

## Overview

This project implements a time-series based Network Intrusion Detection System using the ARIMA (AutoRegressive Integrated Moving Average) model on the CICIDS2017 dataset.

The model analyzes network traffic patterns and identifies suspicious activities by detecting anomalies in prediction residuals.

---

## Features

- Network traffic analysis using the CICIDS2017 dataset
- Data preprocessing and cleaning
- Time-series forecasting with ARIMA
- Residual-based anomaly detection
- Visualization of detected intrusions
- Model performance evaluation using RMSE

---

## Dataset

Dataset: CICIDS2017

File used:

Monday-WorkingHours.pcap_ISCX.csv

Dataset Source:

https://www.unb.ca/cic/datasets/ids-2017.html

---

## Project Workflow

1. Load the CICIDS2017 dataset
2. Perform data preprocessing
3. Analyze network traffic labels
4. Select Flow Packets/s as the time-series feature
5. Apply differencing to obtain stationarity
6. Split the data into training and testing sets
7. Train an ARIMA model
8. Generate traffic predictions
9. Evaluate model performance using RMSE
10. Detect anomalies using residual thresholding
11. Visualize intrusion detection results

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Statsmodels
- Scikit-learn
- Jupyter Notebook

---

## Results

- Successfully trained an ARIMA model on network traffic data.
- Forecasted future traffic values.
- Detected anomalous traffic using residual analysis.
- Visualized detected intrusions on network traffic.

---

## Future Improvements

- Compare ARIMA with LSTM and Transformer models
- Hyperparameter tuning for improved forecasting
- Support multiple CICIDS2017 attack categories
- Real-time intrusion detection using streaming data

---

## Author

**Pooja Pranavi**
## Visualization

The figure below shows the ARIMA forecast and detected anomalies.

![Intrusion Detection Result](results/intrusion_detection_result.png)


