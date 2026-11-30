# network-attack-detector
Network intrusion detection on UNSW-NB15 using Random Forest and XGBoost, with a Streamlit demo
Network Attack Detector
A machine learning model that flags malicious network traffic, trained on the UNSW-NB15 dataset and served through a Streamlit app.
What the app does
Upload a CSV of network flow records. The app returns:
an attack probability for every flow
a Normal / Attack prediction
an adjustable attack threshold (0.1 to 0.9) to trade false alarms against missed attacks
accuracy against true labels, if the uploaded CSV has a label column
The app needs the columns listed in the sidebar ("Required columns"). Try it with sample_flows.csv.
Pipeline (from network_bucket.ipynb)
Strip column names, drop rows with missing values, drop duplicate rows
Drop id and attack_cat (attack_cat is not used as a feature)
Apply log1p to the numeric columns with absolute skew above 1 (33 columns, chosen on the training file)
Stratified 80/20 train/validation split of the training file
One-hot encode proto, service and state; standard-scale the numeric features; fit on the training split only
Train Random Forest and XGBoost (100 trees each), then tune XGBoost with GridSearchCV (F1, 3-fold)
Evaluate on the separate UNSW-NB15 testing file
Results (from the notebook)
Test F1 on the testing file:
Model	Test F1
Random Forest	0.834
XGBoost	0.837
XGBoost (tuned)	0.832
XGBoost (default settings, saved as model.pkl):
Validation accuracy: 0.93
Test accuracy: 0.85
Test attack recall: 0.96
Test normal recall: 0.78
Tuning did not improve test F1 over the default model.
Run locally
pip install -r requirements.txt
streamlit run app.py
Files
File	Purpose
app.py	Streamlit app
network_bucket.ipynb	Training and evaluation notebook
model.pkl	Trained XGBoost model
preprocessor.pkl	Fitted encoder and scaler
skewed_cols.pkl	Columns that get log1p
sample_flows.csv	200 sample rows from the testing file
requirements.txt	Python dependencies
Data
UNSW-NB15 (Australian Centre for Cyber Security). The raw training and testing CSVs are not included; download them from the official source to rerun the notebook.
Stack
Python, pandas, NumPy, scikit-learn, XGBoost, Streamlit
