# HelpDeskPro NLP Project

This project uses Natural Language Processing (NLP) and machine learning to classify customer support messages into four categories:

- Billing issues
- Technical problems
- Account access issues
- General inquiries

## Project Goal

The goal of this project is to help HelpDeskPro automatically route customer messages to the correct support team. This can help reduce response time, improve the accuracy of ticket routing, and improve customer satisfaction.

## Dataset

I created a synthetic dataset containing 1,000 customer support messages.

The dataset includes:

- Customer message
- Category label
- Customer tier: standard or premium
- Communication channel: email or chat

Each of the four message categories contains 250 messages.

I checked the dataset for missing information and duplicate rows. I found no missing information and no duplicate rows.

## Project Files

The repository contains the following files:

- HelpDeskPro_NLP_Project.ipynb – My main Jupyter Notebook containing the project code, model training, testing, results, and written explanations.
- NLP Document.docx – My written project document.
- data/helpdeskpro_dataset.csv – My original dataset containing 1,000 customer messages.
- data/helpdeskpro_cleaned_dataset.csv – My dataset containing the original information and cleaned customer messages.
- README.md – An overview of my project, files, methods, and results.

## Data Preparation

I prepared the customer messages before building my models. My preparation included:

- Changing text to lowercase
- Removing punctuation and special characters
- Removing extra spaces
- Keeping common words that may be important to the meaning of a message
- Keeping the original customer messages for comparison

I saved the cleaned information as a separate dataset so my original dataset remained unchanged.

## Models Tested

I successfully built and tested two machine learning approaches:

- TF-IDF with Logistic Regression
- Long Short-Term Memory (LSTM)

I also attempted to use pretrained sentence embeddings and the DistilBERT transformer model. However, the required external model files could not be downloaded because of a connection problem with the external model service. I documented these attempts in my project.

## Main Model Results

My main test results were:

- TF-IDF with Logistic Regression: 100% test accuracy
- LSTM: 100% test accuracy

Both models performed well on my main test dataset. However, because the dataset is synthetic and contains a limited number of message patterns, these results may not represent how the models would perform with real customer messages.

## Error and Robustness Testing

I tested my TF-IDF and Logistic Regression model using new customer messages that were different from the original message examples.

I also tested short, informal, and misspelled messages. During this test, the original model correctly classified 7 out of 8 messages, resulting in 87.5% accuracy.

The message "system not workin" was incorrectly classified as an account access issue instead of a technical problem.

To improve the model, I added more short and informal technical support examples to the training data and trained a new version of the model. After the improvement, the model correctly classified all 8 test messages.

This test showed that adding more varied training examples can help the model better understand short and informal customer messages.

## Fairness Analysis

I tested the model to determine whether it performed differently for standard and premium customers.

My results were:

- Standard customers: 100 messages tested with 100% accuracy
- Premium customers: 100 messages tested with 100% accuracy

I did not find a difference in model performance between the two customer groups in my test dataset.

## Reliability Analysis

I also compared model performance for email and chat messages.

My results were:

- Email: 95 messages tested with 100% accuracy
- Chat: 105 messages tested with 100% accuracy

I did not find a difference in model performance between email and chat messages in my main test dataset. However, my robustness testing showed that short, informal, and misspelled messages may be more difficult for the model.

## Deployment Recommendation

Based on my results, I would recommend testing the model in a controlled environment before using it to automatically route all customer messages.

I would initially use the model to assist support employees rather than completely replace human review. Messages that the model is unsure about should be reviewed by a support employee.

Before full deployment, I would also:

- Test the model with real customer messages
- Continue monitoring model accuracy
- Check performance across customer tiers
- Check performance across email and chat messages
- Monitor incorrect ticket routing
- Protect customer information
- Add new training examples when new types of messages or errors are identified

## Project Limitations

The main limitation of this project is that I used a synthetic dataset created from a limited number of message patterns. The high accuracy results may not represent how the models would perform with real customer messages.

Before using the model in a production environment, I would test it with a larger and more varied collection of real customer messages.

## Tools and Libraries Used

I used the following tools and libraries during this project:

- Python
- Visual Studio Code
- Jupyter Notebook
- GitHub
- pandas
- scikit-learn
- TensorFlow
- matplotlib
- Sentence Transformers
- Hugging Face Transformers

## Conclusion

In this project, I developed and tested a system for classifying HelpDeskPro customer messages. My results showed that Natural Language Processing and machine learning can be used to identify different types of customer support requests.

My TF-IDF with Logistic Regression model and my LSTM model both performed well on the main test dataset. My additional testing also showed the importance of including varied and realistic customer messages in the training data.

Before using the system in a real business environment, I would conduct additional testing with real customer data, use human review when necessary, and continue monitoring the model for accuracy, fairness, reliability, and possible risks.

## Author

Terry House
