## Abstract 
An online comment can range from serious to funny and from negative to positive. All comments are subjective to the content it responds to and the context of other comments. The goal of this project is to predict the public reaction to a reddit comment. Reddit is an online platform with a lot of user freedom. Its topics range from social media to political discussions and sports commentary. Any user can post or respond to almost anything. The comments of reddit therefore differ in content and hopefully provide general constraints for a ‘good’ or ‘bad’ comment.

_Keywords: natural language processing, project, reddit, comment, score, prediction_

## Motivation
In our research for a natural language problem we came across the problem of predicting whether a comment on Reddit will be upvoted or downvoted. We found a dataset with 2 million upvoted comments and 2 million downvoted comments. The features of the dataset are explained in the first entry of our abstract. 

The two papers that we found about reddit post popularity prediction provided several ways to approach this problem with the use of natural language processing and machine learning. In the 'Predicting reddit post popularity' 2 paper the author concludes that, with multi-class Naive bayes, there was a slight improvement but there was still much room for experimentation.

For this project we will experiment with different classifiers, both binary and multi-class. We will also look into neural networks such as TensorFlow and maybe even deep learning. For the preliminary experiments we will start with finding ways of processing the data set in such a way that the text is clean and the features given in the dataset provide us with helpful insights in how we can improve the prediction of a comment. 

## Introduction
Reddit calls itself 'the front page of the internet', and as it is almost 14 years old the content that can be found on the website is massive. Currently it has 1.2 million subreddits which are frequented by large amounts of users. And these users also comment on posts.
Comments are very subjective and even more freely interpretable when intonation and other aspects of speech are missing. Text comments are either appreciated or disliked by the public and the same comment could be appreciated differently in a different context. Hence, predicting the response to a comment by examining only the text is no trivial task. However, there could be something else that defines a comment that is likely to be appreciated and if not there is at least a probability to be found by comparison of the large database.
Inherently the task at hand is a simple classification task learning whether or not a comment will be received positive or not, however use of language is also connected to context on what it comments, therefore the relation between the parent comment and the comments is very important when deciding whether a response on a comment will be appreciated by the public or not. 
