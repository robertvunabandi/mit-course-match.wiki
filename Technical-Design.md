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

### Interacting with the Classifier: Converting Questions to Numbers

**Purpose:** This section focuses in greater detail on how our backend builds up the classifier.

In order to get from questions and answers to a vector, we created a system that allows us to easily convert answers to vectors. We have a `data_format` folder which contains `questions` and `mappings`. 

#### Questions

In the `data_format` folder, `questions` are `.txt` files that contain a set of questions. The file names for `questions` have the following pattern: 
```
q-{question_set_id}.txt
```
That is, it's a file name with a `question_set_id` for that set of questions. The `question_set_id` for questions is a `3` digits numbers (we hope we should never deal with over 1000 set of questions...). Inside of each question file, we have the following:
```
[string] question_id
[string] question_text
[comma-separated-list] question_answer_list
```
which is a pattern that's repeated. The `question_id` is a string of 4 characters, where each character is either a digit or a letter. The `question_text` and `question_answer_list` are pretty self-explanatory. For example, one question file, `q-314.txt`, may look like this:
```
3d1a
How old are you?
1, 3, 5, none of those
di1s
Do you like cake?
yes, no
```

#### Mappings
Mapping is a file that determines how questions map to numbers. Note that most of our mappings will involve ONE_HOT mappings. The mapping file names will have the format:
```
m-{question_set_id}-{question_mapping_id}.txt
```
The `question_mapping_id` is the same as before (3 digit number), but the `question_mapping_id` is a 5 digit numbers. These numbers, by the way, can be random! We can have multiple mappings with the same `question_set_id`, but they cannot have the same `question_mapping_id`. This will allow us to define multiple mappings. The mapping file will look like this:
```
[string] question_id
[semi-colon-separated-list] vector mappings, vectors are a [comma-separated-list] of numbers.
```
An example of the mapping for the previous set of question `q-314.txt` is the following (named `m-314-15926.txt`):
```
3d1a
0,0,0,1;0,0,1,0;0,1,0,0;1,0,0,0
# using ONE_HOT! <- comments like this are allowed, but only on their own line.
di1s
0,1;1,0
```
#### Data
The data collected will, of course, be in relation to the mapping. This data assumes to contain the course as well. The format of the data will be the following. 

Since we need multiple data for one question set, the data for that question set will be stored in a folder named:
```
d-{question_set_id}
```
which will live inside the `data` directory. Inside the directory, each data `.txt` file will be named 
```
d-{question_set_id}-{data_id}.txt
```
where `data_id` is a 6 character alphanumeric string. This string can accommodate for `2,176,782,336` data points, which is way beyond what we expect to ever record. However, this means that whenever we generate a new id, the chances of collusion are extremely small. Although this data lives under the `question_set_id` data folder, we still want to include this `question_set_id` in the file name of the data because it clearly ties the data to a specific question set. 

The content of each data file will have, in its very first line, a string representing the course. Then, every subsequent line will be the following:
```
[string] question_id
[string] answer
```
where the answer is the actual, textual string answer that the user responded to when the data was generated. This allows us to detach the data from the mapping used.

#### Notes

- The list of questions in the mapping doesn't have to have the same ordering as the list of questions. However, all the question ids must be present in the mapping! In addition, it won't tolerate question ids that weren't there initially.
- The order of the answer mapping must match the order of the answers in the question file. 
- Comments can be inserted into the mapping using `#`. Our parsing will simply ignore that. As in the example, comments can only be added to their own lines. 
- We will actually build a tool to generate mappings, as this process can be tedious. 

### Interacting with the Classifier: Tools Design

_Coming Soon_

# Other Needs

To see the questions, take a look at the data folder. To see the MIT courses, take a look at the courses file. _TODO: Add these files_