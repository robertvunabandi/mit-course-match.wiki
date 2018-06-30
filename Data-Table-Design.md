We will be storing our data using MySQL. To do so, we explicitly define the tables used in MITCourseMatch and their use cases.

# Tables

For each table, we will describe what it's used for, show its structure, and give its MySQL description. 

## `Questions`

### Usage

This is a table that will store all of our questions. 

### Structure

- **QuestionID:** Unique integer id for this row
- **Question:** String representing the question

### MySQL Description: TODO AFTER TABLE CREATION

| Field | Type | Null | Key | Default | Extra |
|:---|:---|:---|:---|:---|:---|

## `AnswerChoices`

### Usage

This is a table that will store the answers to various questions. So, the same question can have multiple answers choices.  

### Structure

- **AnswerChoiceID:** Unique id for this choice
- **QuestionID:** `QuestionID` from `Questions`
- **Choice:** String representing the choice

### MySQL Description: TODO AFTER TABLE CREATION

| Field | Type | Null | Key | Default | Extra |
|:---|:---|:---|:---|:---|:---|

## `QuestionSets`

### Usage: TODO


### Structure

- **QuestionSetID:** Unique id for this row
- **QuestionSetName:** (Optional) Name of this question set

### MySQL Description: TODO AFTER TABLE CREATION

| Field | Type | Null | Key | Default | Extra |
|:---|:---|:---|:---|:---|:---|

## `QuestionMappings`

### Usage

This is what determines what questions are in a question set. 

### Structure

- **QuestionMappingID:** Unique id for this row
- **QuestionSetID:** `QuestionSetID` coming from `QuestionSets`
- **QuestionID:** `QuestionID` coming from `Questions`

### MySQL Description: TODO AFTER TABLE CREATION

| Field | Type | Null | Key | Default | Extra |
|:---|:---|:---|:---|:---|:---|

## `MappingSets`

### Usage

The power of this project is that we can define a specific mapping for an answer. However, we need to tie a set of answer choice mappings to a given question set. So, starting off here, we map question set ids to a mapping set id. 

### Structure

- **MappingSetID:** Unique id for this row
- **QuestionSetID:** `QuestionSetID` coming from `QuestionSets`
- **MappingSetName:** (Optional) name of this mapping

### MySQL Description: TODO AFTER TABLE CREATION

| Field | Type | Null | Key | Default | Extra |
|:---|:---|:---|:---|:---|:---|

## `AnswerMappings`

### Usage

This is a table that is used to map a given answer to a given vector. The criteria for the map is that all the answers of the same question (found by `QuestionID`) must have the same dimension. Vectors are just a string of comma separate floating or integer numbers. These numbers will always be treated as floating even if stored as integers.

### Structure

- **MappingSetID:** `MappingSetID` coming from `MappingSets`
- **QuestionSetID:** `QuestionSetID` coming from `QuestionSets`
- **AnswerChoiceID:** `AnswerChoiceID` coming from `AnswerChoices`
- **Vector:** Actual vector map for this choice. This is a a list of numbers. For example, a mapping of the vector `[[1 2 0]]` will be stored as the string `"1,2,0"`. 

### MySQL Description: TODO AFTER TABLE CREATION

| Field | Type | Null | Key | Default | Extra |
|:---|:---|:---|:---|:---|:---|

## `Courses`

### Usage

This is a read only table for MIT courses. This table will contain about `20something` rows, each of which is an MIT course.

### Structure

- **CourseNumber:** The official MIT course number
- **CourseName:** The official name of the MIT course

### MySQL Description: TODO AFTER TABLE CREATION

| Field | Type | Null | Key | Default | Extra |
|:---|:---|:---|:---|:---|:---|

## `Responses`

### Usage

This is a table indicating a given response instance. It doesn't contain the responses themselves, but it contains quick details about the response. 

### Structure

- **ResponseID:** Unique id for this row
- **QuestionSetID:** `QuestionSetID` coming from `QuestionSets`
- **TimeCreated:** Time of when this response was stored in the database
- **CourseNumber:** (Optional) this is the label for this response. When a response is labeled, we can use it to make our model better. 

### MySQL Description: TODO AFTER TABLE CREATION

| Field | Type | Null | Key | Default | Extra |
|:---|:---|:---|:---|:---|:---|

## `ResponseMappings`

### Usage

This is the table that shows the choices that were answered for given responses.

### Structure

- **ResponseID:** `ResponseID` coming from `Responses`
- **QuestionID:** `QuestionID` coming from `Questions`
- **AnswerChoiceID:** `AnswerChoiceID` coming from `AnswerChoices`. This choice better have the same `QuestionID` in its table as in this row.

### MySQL Description: TODO AFTER TABLE CREATION

| Field | Type | Null | Key | Default | Extra |
|:---|:---|:---|:---|:---|:---|