## Users
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| firstName      | varchar   | not null              |
| lastName       | varchar   | not null              |
| hashedPassword | varchar   | not null              |
| emailAddress   | varchar   | not null, unique      |

## Posts
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| title       | varchar   | not null              |
| textField   | text      | not null              |
* userId references Users table

## topicsFollows (BONUS)
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| topicId     | integer   | not null, foreign key |
* userId references Users table
* topicId references Topics table


## Topics
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | varchar   | not null              |



## postsTopics
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| postId      | integer   | not null, foreign key |
| topicId     | integer   | not null, foreign key |

## Comments

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| body        | text      | not null              |
| userId      | integer   | not null, foreign key |
| postId      | integer   | not null, foreign Key |