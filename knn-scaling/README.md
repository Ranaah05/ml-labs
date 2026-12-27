# Predicting exam scores: linear regression vs. KNN

We predicted exam scores for 80 made-up students from hours studied, attendance, sleep, assignments finished and favorite music genre.

| Model | R² |
|---|---|
| Linear regression | 0.74 |
| KNN, not scaled (k=5) | 0.56 |
| KNN, scaled (k=5) | 0.49 |

5-fold cross-validation, repeated 5 times.

- **Why scaling hurt:** sleep and assignments barely track the exam score, and they also have small ranges. Without scaling, KNN mostly ignored them. Scaling gave them the same say as hours studied. That's our best explanation.
- **More neighbors helped** up to about 9 (R² 0.52). Letting closer neighbors count more got it to 0.54.
- **KNN never predicted very high or very low scores**, because it averages real students.

With only 80 students, the scores moved between folds by more than the gap between scaled and not scaled. So this shows scaling didn't help here. It doesn't prove that it hurts.

Rerunning the notebook needs `Group3_Music_Genre.csv`, which came from the course and isn't included.

## Credits

A group project by Group 3 (OMAC) for CS407, Principles of Machine Learning:

- Raner ([@Ranaah05](https://github.com/Ranaah05))
- Audrey Saidel ([@au1rey](https://github.com/au1rey))
- Rohit Binoy
