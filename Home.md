Welcome to the ckc00g wiki!

* registration: only by referrals from existing users

## notes
* The default authentication user contains `username`. We need to assemble the authentication user from scratch to get rid of it.
* The package `djangorestframework` has automates the REST API generation.
* The frontend and backend are totally decoupled. As a side effect, we need `django-cors-headers` to allow axios request from the frontend server.