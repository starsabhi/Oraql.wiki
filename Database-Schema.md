# Database Schema

![image](https://user-images.githubusercontent.com/95883222/163646085-82bc0651-9784-4b96-a7f8-e2a7f05b82b7.png)

#  Users
|column name | data type | details  |
|------------|-----------|----------|
|   id       | integer   | not null, primary key|
| username | string(20) | unique, not null|
|email|string|not null, unique, indexed|
|password|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* Index on email, unique: true


# Questions
|column name | data type | details  |
|------------|-----------|----------|
|   id       | integer   | not null, primary key|
| content| text| not null|
|userId | integer | not null, foreign key|
|tagId | integer | not null, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* userId references users table
* tagId references tags table

# Answers
|column name | data type | details  |
|------------|-----------|----------|
|   id       | integer   | not null, primary key|
| content| text | not null|
|userId | integer | not null, foreign key|
|questionId|integer|not null, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* userId references users table
* questionId references questions table


# Tags
|column name | data type | details  |
|------------|-----------|----------|
|   id       | integer   | not null, primary key|
| tagName| string(20) | not null, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|


# Relationship
* one to many: question belongsTo tag
* one to many:  user hasMany question 
* one to many:  user hasMany answer
* one to many:  question hasMany answer



# Bonus
## Comments
|column name | data type | details  |
|------------|-----------|----------|
|   id       | integer   | not null, primary key|
| content| text | not null|
|userId | integer | not null, foreign key|
|answerId|integer|not null, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* userId references users table
* answerId references Answer table

Bonus relationships:
* one to Many  user hasMany comment
* one to many  answers hasMany comment


