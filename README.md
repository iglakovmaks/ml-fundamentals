# How Does Machine Learning Actually Work?

[Read the article](https://iglakov.ru/blog/ml-fundamentals/) · [Open the executed notebook](review-time.ipynb)

How long will 18 flashcards take? Start with a hand-written rule, learn a line from six sessions, and see how a single interruption shifts the prediction. All nine sessions are synthetic. No user data is involved.

![Fitted review time and three unseen sessions](review-time.png)

## Run it

With Python 3.13 on macOS or Linux, run these commands from the repository root.

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyter lab review-time.ipynb
```

Select **Run → Run All Cells**. The notebook also exports the figure above.

## Check your results

| Rule | Training MSE (s²) | Test MAE (s) | Estimate for 18 cards |
| --- | ---: | ---: | ---: |
| 5 + 4 × cards | 15.00 | 4.67 | 77.00 s |
| 9.2 + 3.76 × cards | 10.80 | 3.11 | 76.88 s |

The two estimates at 18 cards almost coincide. At the ends of the range the slopes matter more. Try changing the length of the break in the last cell and compare the fitted slopes.

[How scikit-learn fits the line](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LinearRegression.html)
