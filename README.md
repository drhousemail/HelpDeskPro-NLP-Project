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
- Keeping words in their original form
- Keeping rare words, abbreviations, and possible misspellings
- Keeping the original customer messages for comparison

I saved the cleaned information as a separate dataset so my original dataset remained unchanged.

## Training and Testing Data

I divided my 1,000 customer messages into training and testing data.

I used:

- 800 messages for training
- 200 messages for testing

I kept the four customer support categories represented in both the training and testing data.

## Models Tested

I successfully built and tested two machine learning approaches:

- TF-IDF with Logistic Regression
- Long Short-Term Memory (LSTM)

The TF-IDF with Logistic Regression model provided a simple baseline for classifying customer messages.

The LSTM model provided a more advanced approach that can learn patterns based on the order of words in customer messages.

## Main Model Results

My main test results were:

- TF-IDF with Logistic Regression: 100% test accuracy
- LSTM: 100% test accuracy

Both models performed well on my main test dataset.

However, because the dataset is synthetic and contains a limited number of message patterns, these results may not represent how the models would perform with real customer messages.

## Confusion Matrix

I created a confusion matrix to examine the predictions made by my TF-IDF with Logistic Regression model.

The model correctly classified all 50 test messages in each of the four customer support categories, for a total of 200 correct predictions.

There were no incorrect predictions during this test.

## Error Analysis

I tested my TF-IDF with Logistic Regression model using eight new customer messages that were written differently from the messages used to create my original dataset.

The model correctly classified all eight new messages.

Although I did not find errors during this test, I recognized that real customer messages may contain spelling mistakes, informal language, short phrases, or unclear information.

For this reason, I performed additional robustness testing.

## Robustness Testing

I tested my model using eight short, informal, and misspelled customer messages.

The original model correctly classified 7 out of 8 messages, resulting in 87.5% accuracy.

The message "system not workin" was incorrectly classified as an account access issue instead of a technical problem.

This showed that the model may have difficulty understanding some very short, unclear, or misspelled customer messages.

## Model Improvement

To improve the model, I added eight short and informal technical support examples to the training data.

I then trained a new version of the TF-IDF with Logistic Regression model and tested it again using the same eight challenging messages.

After the improvement, the model correctly classified all eight messages, including "system not workin."

The improved model achieved 100% accuracy on this small robustness test.

This test showed that adding more varied examples to the training data can help the model better understand short and informal customer messages.

However, I would need to test the improved model with a larger set of new messages to make sure the improvement works consistently.

## Fairness Analysis

I tested the model to determine whether it performed differently for standard and premium customers.

My results were:

- Standard customers: 100 messages tested with 100% accuracy
- Premium customers: 100 messages tested with 100% accuracy

I did not find a difference in model performance between the two customer groups in my test dataset.

This suggests that the model performed consistently for both standard and premium customers during this test.

Because my dataset is synthetic, I would continue checking fairness using real customer data before using the model in a production environment.

## Reliability Analysis

I compared model performance for email and chat messages.

My results were:

- Email: 95 messages tested with 100% accuracy
- Chat: 105 messages tested with 100% accuracy

I did not find a difference in model performance between email and chat messages in my main test dataset.

However, my robustness testing showed that short, informal, and misspelled messages may be more difficult for the model to classify correctly.

## Deployment Recommendation

Based on my results, I would recommend testing the model in a controlled environment before using it to automatically route all customer messages.

I would initially use the model to assist support employees rather than completely replace human review.

Messages that the model is unsure about should be reviewed by a support employee.

Before full deployment, I would also:

- Test the model with real customer messages
- Continue monitoring model accuracy
- Check performance across customer tiers
- Check performance across email and chat messages
- Monitor incorrect ticket routing
- Protect customer information
- Add new training examples when new types of messages or errors are identified
- Periodically retrain and reevaluate the model

## Project Limitations

The main limitation of this project is that I used a synthetic dataset created from a limited number of message patterns.

The high accuracy results may not represent how the models would perform with real customer messages.

The robustness test also used a small number of manually created test messages. Therefore, the 100% accuracy achieved after improving the model should not be viewed as proof that the model will correctly classify all informal or misspelled messages.

Before using the model in a production environment, I would test it with a larger and more varied collection of real customer messages.

## Tools and Libraries Used

I used the following tools and libraries during this project:

- Python
- Visual Studio Code
- Jupyter Notebook
- GitHub
- pandas
- scikit-learn
- TensorFlow/Keras
- matplotlib

## How to Access the Project

The main project is stored in this GitHub repository.

The Jupyter Notebook contains my Python code, model development, testing, results, and written explanations.

The data folder contains my original and cleaned CSV datasets.

The project can be downloaded or cloned from GitHub and opened using Visual Studio Code with the Python and Jupyter extensions installed.

## Conclusion

In this project, I developed and tested a Natural Language Processing system for classifying HelpDeskPro customer messages into billing issues, technical problems, account access issues, and general inquiries.

My TF-IDF with Logistic Regression model and my LSTM model both achieved 100% accuracy on the main test dataset.

My additional robustness testing showed that short, informal, and misspelled messages can be more difficult for the model. After adding more varied technical support examples to the training data, the model improved on the small robustness test.

My fairness and reliability testing did not identify differences in performance between standard and premium customers or between email and chat messages in the main test dataset.

Overall, my results show that Natural Language Processing and machine learning could help HelpDeskPro organize and route customer messages more efficiently. Before using the system in a real business environment, I would conduct additional testing with real customer data, use human review when necessary, and continue monitoring the model for accuracy, fairness, reliability, and possible risks.

## Author

Terry House
