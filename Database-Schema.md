#  users
|column name | data type | details  |
|------------|-----------|----------|
|   id       | integer   | not null, primarykey|
| username | string | unique,not null|
|email|string|not null,unique,indexed|
|password|string.binary|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* Index on email, unique: true


# Questions
|column name | data type | details  |
|------------|-----------|----------|
|   id       | integer   | not null, primarykey|
| content| text| not null|
|userId | integer | not null, foreign key|
|tagId|integer|not null, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* userId references users table
*tagId references Tag table

# Answers
|column name | data type | details  |
|------------|-----------|----------|
|   id       | integer   | not null, primarykey|
| content| text | not null|
|userId | integer | not null, foreign key|
|questionId|integer|not null, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* userId references users table
* questionId references Questions table


# Comments
|column name | data type | details  |
|------------|-----------|----------|
|   id       | integer   | not null, primarykey|
| content| text | not null|
|userId | integer | not null, foreign key|
|answerId|integer|not null, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* userId references users table
* answerId references Answer table

# Tags
|column name | data type | details  |
|------------|-----------|----------|
|   id       | integer   | not null, primarykey|
| tagName| string(20) | not null,unique|
|questionId|integer|not null, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* questionId references Questions table

# QuestionTags
|column name|data type | details|
|------------|-----------|----------|
|id         | integer | not null, primary key|
|questionId| integer | not null , foreign key|
|tagId | integer | not null, foreign key|
* tagId references Tags table
* questionId references Questions table


# Relationship
many to many ===>>> question belongsToMany tag
one to many ====>> user hasMany question 
one to many ===>>> user hasMany answer
one to Many ====>> user hasMany comment
one to many ===>>> question hasMany answer
one to many ====>>> answers hasMany comment



