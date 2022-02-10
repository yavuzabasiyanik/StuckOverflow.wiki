## `Users`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | userName | string | not null, unique | 
 | password | string | not null | 
 | firstName | string | not null | 
 | lastName | string | not null | 
 | email | string | not null, unique | 
 | profileUrl | string |  | 


## `Questions`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | message | text | not null | 
 | userId | integer | not null, references `Users` |
 | title | string | not null |  
 | questionImg1 | string |  | 
 | questionImg2 | string |  |
 | questionImg3 | string |  |  

## `Answers`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | message | text | not null | 
 | userId | integer | not null, references `Users` | 
 | questionId | integer | not null, references `Questions` | 
 | answerImg1 | string |  | 
 | answerImg2 | string |  |
 | answerImg3 | string |  | 

## `Upvotes`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | upVote | integer | | 
 | userId | integer | not null, references `Users` | 
 | answerId | integer | not null, references `Answers` | 

## `Downvotes`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | downVote | integer | | 
 | userId | integer | not null, references `Users` | 
 | answerId | integer | not null, references `Answers` | 

