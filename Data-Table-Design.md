We will be storing our data using MySQL. To do so, we explicitly define the tables used in MITCourseMatch and their use cases.

# Tables

For each table, we will describe what it's used for, show its structure, and give its MySQL description. 

## `Questions`

### Usage

This is a table that will store all of our questions. 

### Structure

- **qid:** Unique integer id for this row
- **Question:** String representing the question

### MySQL Description

| Field | Type | Null | Key | Default | Extra |
|:---|:---|:---|:---|:---|:---|
| `qid` | bigint(20) unsigned | NO | PRI | NULL | auto_increment |
| `question` | text | YES  | | NULL    | | |

### Insert Query

```sql
INSERT INTO Questions (question) VALUES ('{question_string}');
```

## `AnswerChoices`

### Usage

This is a table that will store the answers to various questions. So, the same question can have multiple answers choices.  

### Structure

- **aid:** Unique id for this choice
- **qid:** `qid` from `Questions`
- **choice:** String representing the choice

### MySQL Description

| Field | Type | Null | Key | Default | Extra |
|:---|:---|:---|:---|:---|:---|
| `aid` | bigint(20) unsigned | NO | PRI | NULL | auto_increment |
| `qid` | bigint(20) unsigned | NO | | NULL | |
| `choice` | text | YES | | NULL | | |

### Insert Query

```sql
INSERT INTO AnswerChoices (qid, choice) VALUES ({qid}, '{answer_choice}');
```

## `QuestionSets`

### Usage

This is a table to store our sets of question sets. This is mainly such that if we were to delete a question set, we'd delete it here first. In order to do that, we'd have an easy way to find where the question set id is used and cascade delete everywhere else first.

### Structure

- **qsid:** Unique id for this row
- **qs_name:** (Optional) Name of this question set

### MySQL Description

| Field | Type | Null | Key | Default | Extra |
|:---|:---|:---|:---|:---|:---|
| `qsid`    | bigint(20) unsigned | NO | PRI | NULL | auto_increment |
| `qs_name` | tinytext | YES  | | NULL | | |

### Insert Query

```sql
INSERT INTO QuestionSets (qs_name) VALUES ('{question_set_name}');
```

## `QuestionMappings`

### Usage

This is what determines what questions are in a question set. 

### Structure

- **qsid:** `qsid` coming from `QuestionSets`
- **qid:** `qid` coming from `Questions`

### MySQL Description

| Field | Type | Null | Key | Default | Extra |
|:---|:---|:---|:---|:---|:---|
| `qsid` | bigint(20) unsigned | NO | | NULL | | 
| `qid`  | bigint(20) unsigned | NO | | NULL | | |

### Insert Query

```sql
INSERT INTO QuestionMappings (qsid, qid) VALUES ({question_set_id}, {question_id});
```

## `MappingSets`

### Usage

The power of this project is that we can define a specific mapping for an answer. However, we need to tie a set of answer choice mappings to a given question set. So, starting off here, we map question set ids to a mapping set id. 

### Structure

- **msid:** Unique id for this row
- **qsid:** `qsid` coming from `QuestionSets`
- **ms_name:** (Optional) name of this mapping

### MySQL Description

| Field | Type | Null | Key | Default | Extra |
|:---|:---|:---|:---|:---|:---|
| `msid`    | bigint(20) unsigned | NO  | PRI | NULL | auto_increment |
| `qsid`    | bigint(20) unsigned | NO  | | NULL | |
| `ms_name` | tinytext            | YES | | NULL | | |

### Insert Query

```sql
INSERT INTO MappingSets (qsid, ms_name) VALUES ({question_set_id}, '{mapping_set_name}');
```

## `AnswerMappings`

### Usage

This is a table that is used to map a given answer to a given vector. The criteria for the map is that all the answers of the same question (found by `qid`) must have the same dimension. Vectors are just a string of comma separate floating or integer numbers. These numbers will always be treated as floating even if stored as integers.

### Structure

- **msid:** `msid` coming from `MappingSets`
- **qsid:** `qsid` coming from `QuestionSets`
- **aid:** `aid` coming from `AnswerChoices`
- **Vector:** Actual vector map for this choice. This is a a list of numbers. For example, a mapping of the vector `[[1 2 0]]` will be stored as the string `"1,2,0"`. 

### MySQL Description

| Field | Type | Null | Key | Default | Extra |
|:---|:---|:---|:---|:---|:---|
| `msid`   | bigint(20) unsigned | NO   | | NULL | |
| `qsid`   | bigint(20) unsigned | NO   | | NULL | |
| `aid`    | bigint(20) unsigned | NO   | | NULL | |
| `vector` | text                | YES  | | NULL | | |

### Insert Query

```sql
INSERT INTO 
	AnswerMappings (msid, qsid, aid, vector) 
VALUES 
	({mapping_set_id}, {question_set_id}, {answer_id}, '{vector, sring of csv-integers}');
```

## `Courses`

### Usage

This is a read only table for MIT courses. This table will contain about `20something` rows, each of which is an MIT course.

### Structure

- **cn:** The official MIT course number
- **course_name:** The official name of the MIT course

### MySQL Description

| Field | Type | Null | Key | Default | Extra |
|:---|:---|:---|:---|:---|:---|
| `cn`          | tinytext | YES  | | NULL | |
| `course_name` | tinytext | YES  | | NULL | | |

## `Responses`

### Usage

This is a table indicating a given response instance. It doesn't contain the responses themselves, but it contains quick details about the response. 

### Structure

- **rid:** Unique id for this row
- **qsid:** `qsid` coming from `QuestionSets`
- **cn:** (Optional) this is the label for this response. When a response is labeled, we can use it to train our model to become better. 
- **time_created:** Time of when this response was stored in the database

### MySQL Description

| Field | Type | Null | Key | Default | Extra |
|:---|:---|:---|:---|:---|:---|
| `rid` | bigint(20) unsigned | NO | PRI | NULL | auto_increment |
| `qsid` | bigint(20) unsigned | NO | | NULL | |
| `cn` | tinytext | YES | | NULL | |
| `time_created` | datetime(6) | NO | | CURRENT_TIMESTAMP(6) | on update CURRENT_TIMESTAMP(6) | |

### Insert Query

```sql
INSERT INTO Responses (qsid, cn) VALUES ({question_set_id}, {course_number});
```
If the course number is not labeled, use this query instead:

```sql
INSERT INTO Responses (qsid) VALUES ({question_set_id});
```

## `ResponseMappings`

### Usage

This is the table that shows the choices that were answered for given responses. We can get the question set that this belongs to using the response id and fetch it from `Responses` table.

### Structure

- **rid:** `rid` coming from `Responses`
- **qid:** `qid` coming from `Questions`
- **aid:** `aid` coming from `AnswerChoices`. This choice better have the same `qid` in its table as in this row.

### MySQL Description

| Field | Type | Null | Key | Default | Extra |
|:---|:---|:---|:---|:---|:---|
| `rid` | bigint(20) unsigned | NO | | NULL | |
| `qid` | bigint(20) unsigned | NO | | NULL | |
| `aid` | bigint(20) unsigned | NO | | NULL | | |

### Insert Query

We'll probably have to insert multiple values here for a given question set response.

```sql
INSERT INTO 
	ResponseMappings (rid, qid, aid) 
VALUES 
	({response_id}, {question_set_id}, {answer_id});
```

# Useful Queries

#### All Questions In a Question Set

Get all the questions that are in a given question set based on the question set id `{qsid}`:

```sql
SELECT Questions.qid, Questions.question 
FROM 
	QuestionSetMapping 
	JOIN Questions ON QuestionSetMapping.qid = Questions.qid 
WHERE QuestionSetMapping.qsid = {qsid}
```

#### Number of Labeled Responses

Find the number of labeled responses in the database

```sql
SELECT COUNT(1) as labeled_responses_count
FROM Responses
WHERE cn IS NOT NULL
```

#### Number of Labeled Responses For Question Set

Find the number of labeled responses in the database for a given question set with question set id `{qsid}`:

```sql
SELECT COUNT(1) as labeled_responses_count
FROM Responses
WHERE cn IS NOT NULL AND qsid = {qsid}
```

# Graphical Relationships

![table_relationships](./table_relationships.png)