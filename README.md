# 🏡 House Price Predictor

A machine learning project to predict house prices using **Linear Regression** and **Random Forest Regression**.  
Dataset: **California Housing Prices** (Scikit-Learn)  
Inspired by *Hands-On Machine Learning with Scikit-Learn, Keras & TensorFlow*.

---

## 📂 Files
- `notebook.ipynb` – Main Jupyter notebook with data exploration, preprocessing, model training, and evaluation  
- `requirements.txt` – Project dependencies  

---

## 📊 Model Performance

| Model              | MAE       | RMSE       | R² Score |
|--------------------|-----------|------------|----------|
| Linear Regression  | 49,594    | 68,498     | 0.667    |
| Random Forest      | –         | –          | **0.816** |

> Random Forest delivered a clear improvement over Linear Regression in terms of predictive accuracy.

---

## 🚀 Future Improvements
- Add more advanced models (XGBoost, LightGBM)  
- Build an interactive UI with **Streamlit** or **Flask**  
- Enhance feature engineering  
- Include additional datasets for richer predictions  

---

## 🔧 How to Run
```bash
# Clone the repository
git clone https://github.com/cyberph3onix/HousePricePredictor.git
cd HousePricePredictor

# Install dependencies
pip install -r requirements.txt

# Run the Jupyter Notebook
jupyter notebook notebook.ipynb
