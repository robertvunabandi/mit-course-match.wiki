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

## Classifier Component

The classifier component will work the following way: 
- It receives, as input, a vector containing a mathematical representation of the responses to the questions. 
- Runs a classifier algorithm in order to classify the data among the `courses`.
- Output a dictionary mapping `courses` to probabilities of the person fitting into those courses. This dictionary ideally will be sent back to the front-end in JSON format, which the front-end can parse and then display to the user. 

### Algorithm

In terms of what algorithm we will use, it depends. Currently, we are in an exploratory phase. We will probably use a deep neural network (DNN). However, what the architecture of the network will be is unknown at this point.

### Platform

We have two choices: 
- Using Tensorflow in the backend and set up our own network
- Using a cloud service to do the work for us and setting up the network in the cloud service

#### Using Tensorflow

It's much simpler to use Tensorflow because we already know how that works. However, if this is needing too much computational power, it may drive the cost of the server hosting really high.

#### Using a Cloud Service

This is a more efficient solution, but at the same time, it's also not free. The advantage is the computation power. The disadvantage is having to set it up. It actually is a pain to learn all the documentation. The most obvious choice currently is Google because it can integrate easily with Tensorflow. 

## Front-End Component

_Coming Soon_

## Back-End Component

The back-end has to provide multiple services. These include serving the web page to the user, collecting data from the users' response to the question, and training or triggering the training of the classifier model periodically.

### Serving The Website

**Purpose:** This section focuses on serving the webpage through various endpoints.

_Coming Soon_

### API Handler

**Purpose:** This section focuses on requests that can be made through AJAX or through a command-line because the responses aren't web pages: they are JSON responses to the requests.

_Coming Soon_

### Interacting with the Classifier

**Purpose:** This section focuses in greater detail on how our backend builds up the classifier.

_Coming Soon_

# Other Needs

To see the questions, take a look at the data folder. To see the MIT courses, take a look at the courses file. _TODO: Add these files_