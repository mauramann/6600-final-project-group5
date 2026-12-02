# Final Technical Report

---

## Problem and Motivation

This project looks to answer the question of whether neural networks can be used to categorize different types of text based on the sentiment of the text. Specifically, the type of text used in this project encompasses technical language in the form of feedback and requests. As graduate students that are in school and working, we balance multiple different responsibilities at once. We think it would be interesting to explore whether neural networks can successfully categorize feedback and requests, since that includes a lot of the information we receive daily in emails and message, in order to help us prioritize which messages and responsibilities we should address first. For example, if the neural network can review the text of a message and correctly categorize it as an issue that needs to be resolved, tagging that would be helpful so it can get priority over other messages that are generic feedback or positive expressions.

## Data

The data was retrieved from an academic article entitled, "A fine-grained labeled dataset for textual sentiment analysis in technical education.", by Singh, Manoj, Subhash Panwar, and Sanju Choudhary. It was published in 2024 in the 57th volume of the Data in Brief journal. The whole data set holds 14,272 observations, which is around 2.4 MB. The data is free to download after accepting terms and conditions from the authors. The main part of the data is the textual piece, which was collected from the All India Council for Technical Education, encompassing written feedback and requests from students, faculty, and other associated members of various technical institutes. Within this data set, two specific features were focused on in training. The 'Description' column held the text data that was transformed into the input features and the 'Type' column held the labels that the models went on to predict. There are seven different sentiment labels extracted from this column, which include 'Appreciation', 'Complaint', 'Enquiry', 'Grievance', 'Required Support', 'Suggestion', and 'Willing to Support'.

## Models

Three different models were trained and evaluated on the data with the exact same data splits. The neural network baseline was a CNN model with one convolution layer and one linear output layer. It utilized a kernel size of 5, or in this context, it looked at 5 words at a time and optimized using Adam. Later, we compared it against a non-neural baseline, which was a TF-IDF Logistic Regression model. Due to the fact that the CNN model didn't perform very well, we wanted to see whether a non-neural model would beat it performance-wise. To see if a more advanced neural network model could also provide better results, we additionally compared the results of a BERT Transformer model. The transformer had pre-trained weights and was fine-tuned. It differed in training from the CNN in that it optimized using AdamW instead.

## Results and Evaluation

Due to the fact that there was an extreme class-imbalance, we focused on maximizing the macro-F1 of the models during training. However, we also reported on accuracy as a secondary metric. The results are below.

| Metric | CNN | TF-IDF | BERT Transformer |
|--------|-----|--------|------------------|
| Macro-F1 | 0.1878 | 0.1770 | 0.1918 |
| Accuracy | 0.5475 | 0.6299 | 0.6324 | 
| Appreciation F1 | 0 | 0 | 0 |
| Complaint F1 | 0.0714 | 0 | 0 |
| Enquiry F1 | 0.3226 | 0.35 | 0.4845 |
| Grievance F1 | 0.7023 | 0.77 | 0.7721 |
| Required Support F1 | 0.2182 | 0.12 | 0.0859 |
| Suggestion F1 | 0 | 0 | 0 |
| Willing to Support F1 | 0 | 0 | 0 |

The BERT Transformer model performed the best in terms of both macro-f1 and accuracy, although both are not too much higher than the TF-IDF model. The CNN neural baseline has the second highest macro-f1, but with that it sacrificed accuracy. The higher macro-f1 score indicates that the BERT Transformer model was better at predicting minority classes. This is also reinforced by the fact that the test accuracy was above the majority-class baseline of 0.6160. The BERT Transformer model is better at predicting the Enquiry class and the majority class, Grievance. The CNN is better at predicting the Required Support and the Complaint class. The TF-IDF model had the most success with the majority class, Grievance, as well. All models could not correctly predict Appreciation, Suggestion, or Willing to Support.

## Comparison

| Model | Test Macro-F1 | Test Accuracy |
|-------|--------|--------------|
| Majority-Class Baseline | 0.1089 | 0.6160 |
| BERT from scratch | 0.1089 | 0.6160 |
| BERT Transformer | 0.1918 | 0.6324 |

To examine what could have contributed to the BERT Transformer performing better, a controlled comparison was done with a BERT model trained from scratch. This means the BERT Transformer had pre-trained weights whereas the BERT model from scratch was starting out with randomly initialized weights. The BERT from scratch model scored exactly the same as the majority-class baseline, indicating it guessed every observation as the majority class label. Since the BERT Transformer out-performed the BERT model from scratch even though everything else about the implementations were the same, this means the pre-trained weights contributed to the BERT Transformer's success. The pre-training meant the BERT Transformer model already understood word meanings and grammar. While the CNN model scored better than the BERT from scratch model in macro-F1, the BERT Tranformer beat it out, suggesting again that the improvement came from pre-training.

## Failure Analysis and Limitations

The biggest failure was the lack of success with any of the models being able to predict the smaller minority classes. Additionally, in many instances, smaller classes were incorrectly predicted to be the majority class. While the BERT Transformer had some success with the smaller classes and was the best performing mode,l it's final macro-F1 score of 0.1918 is still relatively low. A reason for this could be the quality of the data. The largest class made up 61.6% of the data, which creates an extreme imbalance when the model needs to differentiate between 7 different classes. Many of the observations were also smaller text snippets, giving the models less context. As another limitation, the data originated from a narrow focus, technical institutions in India, limiting its generalizability.

## Future Work

In the future, if this experiment were to be continued, we could source more observations for the minority classes to see if that leads to any model improvement. We didn't explore class weighting in this implementation, which could be a good technique for future work with the unbalanced classes. In general, it would also be good to source a different technical textual data set and compare its results to see if this data set just happened to be difficult for the models to learn.