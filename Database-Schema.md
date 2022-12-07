![](https://i.imgur.com/LJYLBm9.png)

## `Users`

| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| username       | string    | not null              |
| email          | email     | not null, unique      |
| hashedPassword | password  | not null              |
| photo          | string    | not null              |

##  `Friends`

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| followingId | integer   | not null, foreign key |   

* `userId` references `Users` table
* `followingId` references `Users` table          

## `Likes`

| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| userId         | integer   | not null              |
| reviewId       | integer   | not null, foreign key |

* `userId` references `Users` table
* `reviewId` references `Reviews` table

## `Movies`

| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| userId         | integer   | not null, foreign key |
| title          | string    | not null              |
| author         | text      | not null              |
| summary        | text      | not null              |
| photo          | string    | not null              |

* `userId` references `Users` table
* `topicId` references `Topics` table

## `Reviews`

| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| userId         | integer   | not null, foreign key |
| images         | text      | not null              |
| rating         | integer   | not null              |
| movieId        | integer   | not null, foreign key |

* `userId` references `Users` table
* `movieId` references `Movies` table
