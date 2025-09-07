# 🚀 Batch vs Online Learning in Machine Learning  

Hands-on example of **Batch vs Online Learning** in ML using `SGDRegressor` 🚀📊  

---

## 📚 What is Batch Learning?  
- Trains on the **entire dataset at once** 🗂️  
- Best for **static datasets** that don’t change often  
- Example: Training on the full `MNIST` dataset at once  

---

## ⚡ What is Online Learning?  
- Trains **incrementally** (one sample or small batches at a time) 🔄  
- Ideal for **streaming data** or huge datasets  
- Example: Predicting stock prices 📈 where new data keeps arriving continuously  

---

## 🎯 Key Takeaways  
✅ **Batch Learning** → Train once on the entire dataset  
✅ **Online Learning** → Update model as new data arrives  
✅ `SGDRegressor` supports online learning with `partial_fit()`  

---

## 🔧 Requirements  
- Python 3.x 🐍  
- NumPy  
- Scikit-learn  

Install dependencies:  
```bash
pip install numpy scikit-learn
