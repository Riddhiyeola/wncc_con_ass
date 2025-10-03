So I am going to part 3 of the technical questions.
3.1 part 1: Subjective Questions

Q1. Data Representation & Preprocessing:
Preprocessing Steps:
•	Tokenization: I will split queries into individual words means separate them.
•	Lowercasing: I will convert all the letters into lower case so there is no need to create more queries.
•	Removal: I will then remove all the general words like “a, the, an, is, are, etc”
•	Lemmatization: then I will convert the words like talking or talked to simply talk. So need not to do extra efforts for words like that.
•	Special Character Removal: I will remove all punctuations and symbols like #, @ etc.
•	Number Removal: I will remove standalone numbers unless they're relevant to coding concepts
Text Representation Method: TF-IDF (Term Frequency-Inverse Document Frequency)
•	TF-IDF captures important words while reducing the weight of commonly used words.
•	It is computationally efficient and performs well on short text queries like those in our case.

Q2. Model Choice & Justification
Selected Model: Logistic Regression with One-vs-Rest strategy
Why is it appropriate:
•	Works well with TF-IDF	
•	Efficient to train and predict, important for a query response system
•	Provides probability estimates for each class
•	Performs well on text classification tasks with limited data
•	Less prone to overfitting than more complex models with small datasets
Challenges:
•	It can underperform if the dataset is small
•	Logistic regression needs more training 

Q3. Evaluation & Improvement Strategies
Evaluation Metrics:
•	Accuracy: Overall correct predictions, normalized from (0 to 1).
•	Precision: How many predicted labels were actually correct.
•	Recall: How many actual labels were correctly predicted.
•	F1-Score: Harmonic mean of precision and recall.
Improvement Strategies:
•	More data: Add more labelled queries per category.
•	Try other models: SVMs or even Transformers (e.g., BERT) for complex queries.
•	Ensemble methods: Combine predictions from multiple models for better performance.