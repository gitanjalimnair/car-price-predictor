# 🚗 Car Price Prediction AI

A Machine Learning web application that predicts the selling price of a used car based on its specifications.

## Features

- Predicts car selling price using a Random Forest Regressor
- Modern Flask web interface
- Glassmorphism UI
- Responsive design
- Deployed using Render

## Tech Stack

- Python
- Flask
- Scikit-learn
- Pandas
- NumPy
- HTML
- CSS
- Gunicorn
- Render

## Dataset

Vehicle Dataset from CarDekho (Kaggle)

## Project Structure

```
CarPricePrediction-App/
│
├── app.py
├── car_price_model.pkl
├── requirements.txt
├── runtime.txt
├── Procfile
├── static/
│   ├── style.css
│   └── car.jpg
├── templates/
│   └── index.html
└── README.md
```

## How to Run

```bash
pip install -r requirements.txt
python app.py
```

Open:

```
http://127.0.0.1:5000
```

## Deployment

This application is deployed on Render using Gunicorn.

## Author

**Gitanjali M Nair**

**Reg No:** 23BHI10012

## Live Demo

https://car-price-predictor-62uj.onrender.com/
