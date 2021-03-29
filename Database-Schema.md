**Table of Contents**
- [Tables](#tables)
  - [`users`](#users)
  - [`events`](#events)
  - [`days`](#days)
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

### `events`
| column name | data type | details |
| :- | :- | :- |
| id | integer | not null, primary key |
| name | varchar(50) | not null |
| description | text | not null |
| start_date | datetime | not null |
| end_date | datetime | not null |
| user_id | integer | not null, foreign key (references `users`) |
<br/>

### `days`
| column name | data type | details |
| :- | :- | :- |
| id | integer | not null, primary key |
| media_source | varchar(500) | not null |
| date | datetime | not null |
| description | text |  |
| event_id | integer | not null, foreign key (references `events`) |
<br/>

### `follows`
| column name | data type | details |
| :- | :- | :- |
| user_id | integer | not null, foreign key (references `users`) |
| event_id | integer | not null, foreign key (references `events`) |