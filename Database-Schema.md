#  users
|column name | data type | details  |
|------------|-----------|----------|
|   id       | integer   | not null, primarykey|
| username | string | not null|
|email|string|not null,unique,indexed|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* Index on email, unique: true


# Questions
|column name | data type | details  |
|------------|-----------|----------|
|   id       | integer   | not null, primarykey|
| content| text| not null|
|userId | integer | not null, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* userId references users table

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

