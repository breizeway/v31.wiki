**Table of Contents**
- [`/`](#)
- [`/signup`](#signup)
- [`/login`](#login)
- [`/discover`](#discover)
- [`/lists/follows`](#listsfollows)
- [`/lists/:list_id`](#listslist_id)
- [`/lists/new`](#listsnew)
- [`/lists/:list_id/picks/:pick_id`](#listslist_idpickspick_id)
- [`/lists/:list_id/picks/new`](#listslist_idpicksnew)

## `/`
For *logged-out* users:
- Redirects to `/discover`

For *logged-in* users:
- Redirects to `/lists/follows`

## `/signup`
For *logged-out* users:
- Displays a signup form.

For *logged-in* users:
- Redirects to `/`

## `/login`
For *logged-out* users:
- Displays a login form.

For *logged-in* users:
- Redirects to `/`

## `/discover`
For *all* users:
- Displays all lists so that the user can browse and discover new lists

## `/lists/follows`
For *logged-out* users:
- Redirects to `/`

For *logged-in* users:
- Displays *only* lists the user has followed

## `/lists/:list_id`
For *all* users:
- Displays the list specified with `list_id`

## `/lists/new`
For *logged-out* users:
- Redirects to `/`

For *logged-in* users:
- Displays the form to add a new list

## `/lists/:list_id/picks/:pick_id`
For *all* users:
- Displays the details of the pick specified with `pick_id`

## `/lists/:list_id/picks/new`
For *logged-out* users:
- Redirects to `/`

For *logged-in* users:
- Displays the form to add a new pick to a list
