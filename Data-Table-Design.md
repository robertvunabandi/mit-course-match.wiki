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

### MySQL Description: TODO AFTER TABLE CREATION

| Field | Type | Null | Key | Default | Extra |
|:---|:---|:---|:---|:---|:---|

## `QuestionMappings`

### Usage: TODO


### Structure

- **QuestionMappingID:** Unique id for this row
- **QuestionSetID:** `QuestionSetID` coming from `QuestionSets`
- **QuestionID:** `QuestionID` coming from `Questions`

### MySQL Description: TODO AFTER TABLE CREATION

| Field | Type | Null | Key | Default | Extra |
|:---|:---|:---|:---|:---|:---|

## `MappingSets`

### Usage: TODO


### Structure

- **MappingSetID:** Unique id for this row
- **QuestionSetID:** `QuestionSetID` coming from `QuestionSets`

### MySQL Description: TODO AFTER TABLE CREATION

| Field | Type | Null | Key | Default | Extra |
|:---|:---|:---|:---|:---|:---|

## `AnswerMappings`

### Usage

This is a table that is used to map a given answer to a given vector. The criteria for the map is that all the answers of the same question (found by `QuestionID`) must have the same dimension. Vectors are just a string of comma separate floating or integer numbers. These numbers will always be treated as floating even if stored as integers.

### Structure

- **AnswerMappingID:** Unique id for this row
- **QuestionSetID:** `QuestionSetID` coming from `QuestionSets`
- **MappingSetID:** `MappingSetID` coming from `MappingSets`
- **AnswerChoiceID:** `AnswerChoiceID` coming from `AnswerChoices`
- **Vector:** Actual vector map for this choice

### MySQL Description: TODO AFTER TABLE CREATION

| Field | Type | Null | Key | Default | Extra |
|:---|:---|:---|:---|:---|:---|