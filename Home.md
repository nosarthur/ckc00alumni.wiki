Welcome to the ckc00g wiki!

* registration: only by referrals from existing users

## notes
* The default authentication user from `django.contrib.au.models` contains `username`. To get rid of it:
    * assemble the authentication user from scratch, starting from `AbstractBaseUser`
    * link the custom auth user model in the app `setting.py`: `AUTH_USER_MODEL = 'api.MyUser'`
    * define a custom user manager from `BaseUserManager` (optional, in case one likes to create user using `manage.py`)
    * define a custom `UserAdmin` class for site admin login (optional, in case one likes to use the admin page)
* The package `djangorestframework` has automates the REST API generation. Use `viewsets` and `Router` to save effort.
    * for the routes to work correctly, `router.register()` should have the `base_name` argument set to the corresponding model
* The frontend and backend are totally decoupled. As a side effect, we need `django-cors-headers` to allow axios request from the frontend server.