![catflix database](https://user-images.githubusercontent.com/50999855/119175936-53589980-ba1f-11eb-9ae9-b7309fb18adc.PNG)

## ```account```
| Column Name |  Data Type  |   Details   |
| ----------- | ----------- | ----------- |
| id          | integer    | not null, primary key|
|email        | string      | not null, indexed, unique|
|hashedPW     | string      | not null |
|membershipId | integer|   not null |
|created_at   | datetime    | not null |
|updated_at   | datetime    | not null |

+ index on ```email, unique : true```

## ```membership```
| Column Name |  Data Type  |   Details   |
| ----------- | ----------- | ----------- |
|id           | integer     | not null, primary key|
| type        | string      | not null, |
|price        | integer     | not null, foreign key |
|created_at   | datetime    | not null |
|updated_at   | datetime    | not null |


## ```defaultIcons```
| Column Name |  Data Type  | Details     |
| ----------- | ----------- | ----------- |
|   id        | integer     | not null, primary key|
|  image      | string      | |


## ```profiles```
| Column Name |  Data Type  |   Details   |
| ----------- | ----------- | ----------- |
|   id        | integer     | not null, primary key|
| iconId      | integer     | not null, foreign key |
| accountId   | integer     | not null, foreign key |
|created_at   | datetime    | not null |
|updated_at   | datetime    | not null |
+ ```accountId``` references ```account``` table
+ ```iconId``` references ```defaultIcons``` table


## ```movies```
| Column Name |  Data Type  |   Details   |
| ----------- | ----------- | ----------- |
|   id        | integer     | not null, primary key|
|title        | string      | not null    |
|image        | string      | not null    |
|description  | string      | not null    |
|cast         | string      | not null    |
|url          | string      | not null    |


## ```bookmarks```
| Column Name |  Data Type  |   Details   |
| ----------- | ----------- | ----------- |
|id           | integer     | not null, primary key|
|profileId    | integer     | not null, foreign key |
|movieId      | integer     | not null, foreign key |
|created_at   | datetime    | not null |
|updated_at   | datetime    | not null |
+ ```profileId``` references ```profiles``` table
+ ```movieId``` references ```movies``` table


## ```likes```
| Column Name |  Data Type  |   Details   |
| ----------- | ----------- | ----------- |
|id           | integer     | not null, primary key|
|profileId    | integer     | not null, foreign key |
|movieId      | integer     | not null, foreign key |
|upvoteDownvote| integer    | not null    |
|created_at   | datetime    | not null |
|updated_at   | datetime    | not null |
+ ```profileId``` references ```profiles``` table
+ ```movieId``` references ```movies``` table

## ```genres```
| Column Name |  Data Type  |   Details   |
| ----------- | ----------- | ----------- |
|id           | integer     | not null, primary key|
|type         | string      | not null |
|created_at   | datetime    | not null |
|updated_at   | datetime    | not null |


## ```movieGenres```
| Column Name |  Data Type  |   Details   |
| ----------- | ----------- | ----------- |
|id           | integer     | not null, primary key|
|genreId      | integer     | not null |
|movieId      | integer     | not null |
|created_at   | datetime    | not null |
|updated_at   | datetime    | not null |

+ ```genreId``` references ```genres``` table
+ ```movieId``` references ```movies``` table

