# Definitions

First, let's define some terminology used here.
- `question_count`: the total number of questions in the questions portion.
- `questions`: the questions used to determine the answers.
- `courses`: the MIT courses. When using a neural network, we will use a softmax in the output layer to determine course probabilities. 

# How This Works

In this project, we will use machine learning to map `questions` to a set of `courses`. There are three components to the project:
- Classifier model component, which is used to classify MIT courses for a student based on a given set of answers to `questions`.
- Front-end component, which is anything related to the website.
- Back-end component, which involves receiving queries from the front-end and running classifications in the back-end. In addition, this will periodically train the model to become better at predicting.
These three components are made with the mindset that they will be used both for testing (like when a person just wants to see how it predicts their results) and training (to collect data and train our existing model to become a better classifier). 

## Machine Learning Component

## Front-End Component

## Back-End Component

# Other Needs

To see the questions, take a look at the data folder. To see the MIT courses, take a look at the courses file. _TODO: Add these files_