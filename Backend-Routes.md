**Table of Contents**
- [`/api/auth`](#apiauth)
  - [`/api/auth/login`](#apiauthlogin)
  - [`/api/auth/logout`](#apiauthlogout)
  - [`/api/auth/signup`](#apiauthsignup)
  - [`/api/auth/unauthorized`](#apiauthunauthorized)
- [`/api/user`](#apiuser)
  - [`/api/:id`](#apiid)
- [`/api/lists`](#apilists)
  - [`/api/lists/:list_id`](#apilistslist_id)
- [`/api/picks`](#apipicks)
  - [`/api/picks/:pick_id`](#apipickspick_id)
- [`/api/follows`](#apifollows)
  - [`/api/follows/:id`](#apifollowsid)

## `/api/auth`
- `GET`
  - Authenticates a user, adding the user info to the current session

### `/api/auth/login`
- `POST`
  - Authenticates user from login form data

### `/api/auth/logout`
- `GET`
  - removes the authenticated user from the session

### `/api/auth/signup`
- `POST`
  - Adds a new user to the `users` database table from signup form data
  - Authenticates user from login form data

### `/api/auth/unauthorized`
- `GET`
  - Returns a JSON object with an error if authentication fails

## `/api/user`

### `/api/:id`
- `GET`
  - Returns a JSON object with the authenticated user's data

## `/api/lists`
- `POST`
  - Adds a new list to the `lists` database table

### `/api/lists/:list_id`
- `GET`
  - Queries the `lists` database table and returns a JSON object with data for the specified list
- `PATCH`
  - Updates an existing list in the `lists` database table
- `DELETE`
  - Deletes an existing list in the `lists` database table

## `/api/picks`
- `POST`
  - Adds a new pick to the `picks` database table

### `/api/picks/:pick_id`
- `GET`
  - Queries the `picks` database table and returns a JSON object with data for the specified list
- `PATCH`
  - Updates an existing pick in the `picks` database table
- `DELETE`
  - Deletes an existing pick in the `picks` database table

## `/api/follows`
- `POST`
  - Adds a new follow to the `follows` database table
- `GET`
  - Queries the `picks` database table and returns a JSON object with followed lists for the authenticated user

### `/api/follows/:id`
- `DELETE`
  - Deletes an existing follow in the `follows` database table
