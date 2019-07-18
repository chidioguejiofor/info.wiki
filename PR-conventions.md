## Title
The title should have the format `#<story-id>: <description>`


## Body
```
#### What does this PR achieve?
#### Any background context?
#### Manual Testing Steps
#### Screenshots:
#### Any new deployment instructions
#### New environmental Variables?
```

## Example
### What does this PR achieve?
- adds the implementation of the signup endpoint
- adds some missing tests in the application 

#### Any background context?
- this endpoint sends a confirm email to the user.

#### Manual Testing Steps
- Migrate DB by running `python manage.py migrate`
- Start app with `npm run server`
- When you hit the `/signup` endpoint you should get the following
```
{
    "status":"success",
    "data": {
         "id": "23323",
         "createdAt": "xyz",
         ...
     }

}

```

#### Screenshots:
- None

#### Any new deployment instructions
- None 

#### New environmental Variables?
- MAIL_GUN_KEY