## `Users`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | userName | string | not null, unique | 
 | password | string | not null | 


## `Questions`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | message | text | not null | 
 | userId | integer | not null, references `Users` | 

## `Answers`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | message | text | not null | 
 | userId | integer | not null, references `Users` | 
 | questionId | integer | not null, references `Questions` | 

## `Votes`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | vote | integer | not null | 
 | userId | integer | not null, references `Users` | 
 | answerId | integer | not null, references `Answers` | 

