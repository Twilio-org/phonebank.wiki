# Server API Documentation

## Notes
- Requests accept either path params or body params (in a JSON body)

## Auth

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
POST /login
- email
- password
```

## Users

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

### Associate question with script
```
POST /scripts/:id/questions
- question_id
- sequence_number
```

### Get all script questions
```
GET /scripts/:id/questions
```
