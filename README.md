# ML labs

Labs from my machine learning class (CS407), done as a group.

| Lab | What we found |
|---|---|
| [Predicting at-risk students](at-risk-students) | A week-long project. Impossible values threw off the scaling, and the fix helped KNN but not everywhere. |
| [Predicting exam scores: linear regression vs. KNN](knn-scaling) | Linear regression won (R² 0.74 vs. 0.56 for KNN). Scaling made KNN a little worse, because it gave weak columns the same say as strong ones. |

## Run one

```bash
pip install -r requirements.txt
jupyter notebook
```

The datasets came from the course, so they aren't included. The results and charts are saved in each notebook.
