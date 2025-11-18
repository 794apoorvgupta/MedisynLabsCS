- OpenAI key was saved in .env file which is not pushed in git

- requirements.txt has all the dependencies

- data folder has all the data files

- model files has all the seriealized files of model - if more than one version is present then version 2 is the final model file to be used

- model_training folder contains all the files for training model
    - sentiment_pred_and_data_prep.ipynb: used to predict sentiment and prepeare data for precition
    - eda.ipynb: for data analysis and trends
    - rating_model_training_v2.ipynb: File used for model training - v1 was part of experimentation but v2 was finalized
    - customer_cohorts_v2.ipynb: File used to identify customer cohorts - v1 was part of experimentation but v2 was finalized
    - medicine_recommendation_system.ipynb: used to train model for medicine recommendation system

- Inference folder has files used for prediction of test data
    - sentiment_pred_data_prep.ipynb: sentiment prediction and test data prep
    - rating_prediction.ipynb - predict rating of medicine for test data
    - customer_cohort_prediction.ipynb: customer cluster prediction on test data
    - get_medicine_recommendation.ipynb: medicine recommendation based on symptoms

- Vector_store folder stores embeddings of training data to fetch similar symptions medicines