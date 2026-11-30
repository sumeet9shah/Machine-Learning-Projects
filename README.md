# Machine-Learning-Projects

Beginner machine learning projects in Python, written as Jupyter notebooks while learning the basics of supervised learning.

## Projects

All notebooks are in [`ML Algorithms/Linear Regression`](ML%20Algorithms/Linear%20Regression):

| Notebook | What it predicts | Dataset |
|---|---|---|
| `Housing Price Prediction.ipynb` | House price from area, bedrooms and age | `homeprices.csv` |
| `Per Capita Income Prediction.ipynb` | Per capita income by year | `india_per_capita_income.csv` |
| `Salary Prediction.ipynb` | Salary from years of experience | `Salary.csv` |
| `Salary Prediction Multivariate.ipynb` | Salary from experience, test score and interview score | `hiring.csv` |

## Run locally

```bash
pip install jupyter pandas numpy matplotlib scikit-learn tensorflow
jupyter notebook
```

Open a notebook from the `ML Algorithms/Linear Regression` folder so the relative CSV paths resolve.

## Licence

MIT. See [LICENSE](LICENSE).
