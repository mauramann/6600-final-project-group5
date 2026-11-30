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

## Comparisons

## Failure Analysis and Limitations

## Future Work