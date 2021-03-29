**Table of Contents**
- [`/`](#)
- [`/signup`](#signup)
- [`/login`](#login)
- [`/app`](#app)
  - [`/app/lists/follows`](#applistsfollows)
  - [`/app/lists/:list_id`](#applistslist_id)
  - [`/app/lists/new`](#applistsnew)
  - [`/app/lists/:list_id/pick/:pick_id`](#applistslist_idpickpick_id)
  - [`/app/lists/:list_id/pick/new`](#applistslist_idpicknew)

## `/`
*This is the spash page with info about the app*
- `GET`

## `/signup`
*This page displays a signup form*
- `GET`
  - Displays signup form
- `POST`
  - Adds a new user from signup form data

## `/login`
*This page displays a login form*
- `GET`
  - Displays login form
- `POST`
  - Authenticates user from login form data

## `/app`
*This is the home page for the app*
- `GET`
  - redirects to `/app/lists/followed`

### `/app/lists/follows`
*This page displays lists you have followed*
- `GET`
  - displays lists you have followed
- `POST`
  - adds a new list to your followed lists

### `/app/lists/:list_id`
- `GET`
  - displays list specified with `list_id`
- `POST`
  - updates list specified with `list_id`

### `/app/lists/new`
- `GET`
  - Displays new list form
- `POST`
  - Creates list from new list form data

### `/app/lists/:list_id/pick/:pick_id`
- `GET`
  - displays detail of pick specified with `pick_id`
- `POST`
  - updates detail of pick specified with `pick_id`

### `/app/lists/:list_id/pick/new`
- `GET`
  - Displays new pick form
- `POST`
  - Creates pick from new pick form data
