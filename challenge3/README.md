# Challenge 3

## Overview of data

Predict user ratings for items on a scale from 1 to 5.

- 7,500 training ratings and 2,500 test observations.
- 200 users and 200 items, with 81.25% matrix sparsity.
- Users have 13–80 observed ratings and items have 23–67.
- RMSE measures prediction error. Lower is better.

## Preprocessing and validation

- Use `user_id` and `item_id` to predict `rating`. Exclude `ID` from modeling.
- Reserve 20% (1,500 ratings) for holdout evaluation using `random_state=42`.
- Tune models using the same five CV folds within the remaining 6,000 ratings.
- Build each fold's training histories using only its training ratings.
- Evaluate the CV-selected configurations on the same holdout pairs.

## Model comparison

| Model | Mean CV RMSE | Holdout RMSE |
|---|---:|---:|
| Mean baseline | 0.9957 | 1.0107 |
| User-based KNN | 0.9212 | 0.8907 |
| Item-based KNN | 0.9134 | 0.8961 |
| Matrix factorization | **0.9048** | **0.8873** |

- User-based KNN selected `KNNBaseline`, 30 neighbors, and MSD similarity.
- Item-based KNN selected `KNNBaseline`, 30 neighbors, and cosine similarity.
- KNN experiments tested `KNNWithMeans` and `KNNBaseline`, neighbor counts of 10, 20, 30, 40, and 60, and MSD, cosine, and Pearson baseline similarities. Pearson baseline shrinkage values were 25, 50, and 100.
- SVD experiments tested 5–100 factors, 20–100 epochs, regularization values of 0.05–0.4, and learning rates of 0.002, 0.005, and 0.01.

We initially attempted ensemble technique but lead to regression with the model. 
We decided to go for a simple 5 fold cross validation since other techniques used 
did not result in a significant evalutation metrics gain. 

## Final Result

We selected **SVD** with `n_factors=100`, `n_epochs=100`,
`reg_all=0.2`, `lr_all=0.005`, and `random_state=42`.
It achieved the lowest mean CV RMSE (**0.9048**) and holdout RMSE
(**0.8873**). Its mean training RMSE across CV folds was **0.6836**.

The final model is refitted on all 7,500 training ratings to generate
`predictions.csv` with 2,500 rows and columns `ID` and `rating`.

**Export correction needed:** The supplied notebook currently rounds predictions
to integers. Its rounded holdout RMSE is **0.9367**, compared with **0.8873**
for decimal predictions. Retain decimal predictions between 1 and 5 to follow
the assignment instructions, and regenerate the CSV.

## How to run

- Install dependencies using `pip install`.
- Place the supplied CSVs in `Raw_Data/`.
- Open the final Challenge 3 notebook and run all cells in order.
