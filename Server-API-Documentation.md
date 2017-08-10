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