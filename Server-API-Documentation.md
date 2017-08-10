# Server API Documentation

## Notes
- Requests accept either path params or body params (in a JSON body)

## Auth
### Registration
Request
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