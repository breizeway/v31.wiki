**Table of Contents**
- [Tables](#tables)
  - [`users`](#users)
  - [`lists`](#lists)
  - [`picks`](#picks)
  - [`follows`](#follows)

## Tables
### `users`
| column name | data type | details |
| :- | :- | :- |
| id | integer | not null, primary key |
| username | varcher(50) | not null, unique |
| email | varchar(100) | not null, unique |
| first_name | varchar(50) | not null |
| last_name | varchar(50) | not null |
| password | varchar(500) | not null |
| profile_image | varchar(500) |  |
<br/>

### `lists`
| column name | data type | details |
| :- | :- | :- |
| id | integer | not null, primary key |
| title | varchar(100) | not null |
| description | text |  |
| start_date | datetime | not null |
| end_date | datetime | not null |
| user_id | integer | not null, foreign key (references `users`) |
<br/>

### `picks`
| column name | data type | details |
| :- | :- | :- |
| id | integer | not null, primary key |
| title | varchar(200) | not null |
| description | text |  |
| date | datetime | not null |
| tmdb_id | integer | not null |
| imdb_id | varchar(50) |  |
| list_id | integer | not null, foreign key (references `lists`) |
<br/>

### `follows`
| column name | data type | details |
| :- | :- | :- |
| user_id | integer | not null, foreign key (references `users`) |
| list_id | integer | not null, foreign key (references `lists`) |
