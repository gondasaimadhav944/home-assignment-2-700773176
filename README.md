# Sai Madhav Gonda
# 700773176
# home-assignment-2
## Q5 – Programming Implementation (Multi-Class Evaluation)
This program assesses the performance of a multi-class classification system using a confusion matrix.
In the confusion matrix:
	Rows represent predicted labels.
	Columns represent actual (true) labels.
	The diagonal elements represent correct predictions (True Positives).
	The sum of each row gives the total number of items predicted for that class (used to calculate Precision).
	The sum of each column gives the total number of actual items in that class (used to calculate Recall).
# Metrics Calculated
Per-Class Precision
Indicates how many predictions for a given class were correct.
It answers: When the model predicts this class, how often is it right?
Per-Class Recall
Shows how many of the true instances of a class were successfully identified.
It answers: Out of all real items in this class, how many did the model detect?

# Averaging Methods
Macro-Averaged Precision and Recall
These are computed by averaging the precision and recall values across all classes.
Each class contributes equally, regardless of how many examples it has.
Micro-Averaged Precision and Recall
These are calculated using totals across all classes combined.
This method gives more importance to classes with more instances.
Using these metrics provides a clearer and more detailed evaluation than relying only on overall accuracy.

# Programming Task Requirements
Write a Python program that:
	Takes the confusion matrix as input.
	Calculates precision and recall for each class.
	Computes macro-averaged precision and recall.
	Computes micro-averaged precision and recall.
	Displays all results in a clear and organized way.
# Bigram Language Model Explanation
A bigram language model predicts the probability of a word based only on the word that comes immediately before it.
Instead of calculating the probability of an entire sentence at once, it approximates the sentence probability by multiplying conditional probabilities:
P(w_1,w_2,...,w_n)≈∏P(w_i∣w_(i-1))

In this assignment, bigram probabilities are estimated using Maximum Likelihood Estimation (MLE):
P(w_i∣w_(i-1))=(Count(w_(i-1),w_i))/(Count(w_(i-1)))

# What the Program Does
The implementation:
	Reads the training sentences.
	Computes unigram counts (single-word frequencies).
	Computes bigram counts (pair frequencies).
	Calculates bigram probabilities using MLE.
	Determines the probability of a sentence by multiplying its bigram probabilities.
The sentence with the higher probability is preferred by the model.
For the given training data:
	P(I love NLP) = 1/3
	P(I love deep learning) = 1/6
Since 1/3 is greater than 1/6, the model selects:
“I love NLP”
because it is more likely according to the training data.

