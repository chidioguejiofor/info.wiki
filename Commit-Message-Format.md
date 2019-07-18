 #### General Commit Structure 
```
<story-type>(short-title): <description>
<blank-line>
<bullet-listed-commit-body>
<blank-line>
[<status> #<story-id>]
```
#### Story Type
```
<story-type> can be either of:
- feat for Features
- chore for Chores
- bug for bug fixes

```
#### Task Status
```
<status> can be either of
- Completes for completed features and bugs
- Maintains for completed features and bugs
- Starts for tasks that have just been started
```

### Example

```
feat(auth): user sign up:

- adds sign up route to the app
- installs pyjwt package


[Starts #12345]
```

