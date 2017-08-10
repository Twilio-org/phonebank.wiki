# Server API Documentation

## Notes
- Routes accept either path params and/or body params (in a JSON body)

## Users

### Properties
```
id - unique user ID
first_name - string
last_name - string
email - string - auth login for user account
password - string - auth password for user account
phone_number - string - E164 formatted phone number
```

### Registration
```
POST /auth/register
- first_name
- last_name
- email
- password
- phone_number
```

### Login
```
POST /auth/login
- email
- password
```

### Retrieve user details
```
GET /users/:id
```

### Update user details
```
PUT /users/:id
- first_name
- last_name
- email
- phone_number
```
Note: Updating password is not supported at this point.

### Deactivate user
```
PATCH /users/:id
```

## Scripts

### Fields
```
name - internal name
body - helper text for canvasser
description - pre-survey body for canvasser to read out
```

### Create new script
```
POST /scripts
- name
- body
- description
```

### Get all scripts
```
GET /scripts
```

### Get script by ID
```
GET /scripts/:id
```

### Update script by ID
```
PUT /scripts/:id
- name
- body
- description
```

### Delete script by ID
```
DELETE /scripts/:id
```

## Questions

### Create new question
```
POST /questions
- title - string - question title eg. Age
- description - string - long form of question eg. How old are you?
- type - string - must be one of [singleselect|multiselect|paragraph]
- response - string - (optional) comma-separated responses for singleselect or multiselect type questions
```

### List all questions
```
GET /questions
```

### Get question by ID
```
GET /questions/:id
```

### Associate question with script
```
POST /scripts/:id/questions
- question_id
- sequence_number - sequential numbering of question in script
```

### Get all script questions
```
GET /scripts/:id/questions
```