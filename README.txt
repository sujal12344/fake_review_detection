Final project — trained on deceptive-opinion.csv

Model performance (test set):

- LogisticRegression: accuracy=0.9219, precision=0.9193, recall=0.9250, f1=0.9221
- MultinomialNB: accuracy=0.9125, precision=0.9231, recall=0.9000, f1=0.9114
- ComplementNB: accuracy=0.9125, precision=0.9231, recall=0.9000, f1=0.9114
- BernoulliNB: accuracy=0.9156, precision=0.9236, recall=0.9062, f1=0.9148
- LinearSVC: accuracy=0.9187, precision=0.9136, recall=0.9250, f1=0.9193
- RandomForest: accuracy=0.8656, precision=0.8774, recall=0.8500, f1=0.8635
- GradientBoosting: accuracy=0.8063, precision=0.7816, recall=0.8500, f1=0.8144
- AdaBoost: accuracy=0.8000, precision=0.7892, recall=0.8187, f1=0.8037
- KNeighbors: accuracy=0.7937, precision=0.8264, recall=0.7438, f1=0.7829
- DecisionTree: accuracy=0.6406, precision=0.6316, recall=0.6750, f1=0.6526

Run:

pip install -r requirements.txt
streamlit run app_streamlit.py


Frontend shows only 3 models: LogisticRegression, KNeighbors, MultinomialNB.
