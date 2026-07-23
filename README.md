# HelpDeskPro-NLP-Project
Natural Language Processing project for automated customer support message classification
HelpDeskPro NLP Project

This project uses Natural Language Processing and machine learning to classify customer support messages into four categories:

Billing issues
Technical problems
Account access issues
General inquiries
Project Goal

The goal of this project is to help HelpDeskPro automatically route customer messages to the correct support team. This can help reduce response time, improve ticket accuracy, and improve customer satisfaction.

Dataset

I created a synthetic dataset containing 1,000 customer support messages.

The dataset includes:

Customer message
Category label
Customer tier: standard or premium
Communication channel: email or chat

Each of the four categories contains 250 messages.

Files
HelpDeskPro_NLP_Project.ipynb — Main Jupyter Notebook containing the project code, testing, and results
NLP Document.docx — Written project report
helpdeskpro_dataset.csv — Original dataset
helpdeskpro_cleaned_dataset.csv — Cleaned dataset used for model development
README.md — Project overview and file description
Models Tested

I successfully built and tested:

TF-IDF with Logistic Regression
LSTM

I also attempted to use pretrained sentence embeddings and DistilBERT, but the required external model files could not be downloaded because of a connection error with the model service.

Main Results
TF-IDF with Logistic Regression: 100% test accuracy
LSTM: 100% test accuracy
Fairness test for standard customers: 100%
Fairness test for premium customers: 100%
Email reliability test: 100%
Chat reliability test: 100%

During a harder test using short, informal, and misspelled messages, the original model achieved 87.5% accuracy.

After I added more short and informal technical support examples to the training data, the improved model correctly classified all eight test messages.

Important Limitation

The dataset used in this project is synthetic and was created from a limited number of message patterns. The high accuracy results may not represent how the models would perform with real customer messages.

Before using the model in a real business environment, I would test it with more varied customer data and continue monitoring accuracy, fairness, and reliability.

Tools Used
Python
Visual Studio Code
Jupyter Notebook
pandas
scikit-learn
TensorFlow
matplotlib
GitHub
Author

Terry House

You can replace the current README text with this, then click Commit changes... in the upper-right corner and confirm the commit.
