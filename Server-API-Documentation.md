# Server API Documentation

## Notes
- Routes accept either path params and/or body params (in a JSON body)
- All non-join objects will return `created_at`, `updated_at` and a unique `id` as common fields

## Resources
- [Users](#users)
- [Scripts](#scripts)
- [Questions](#questions)
- [Contacts](#contacts)
- [Contact Lists](#contact-lists)
- [Campaigns](#campaigns)

## Users

### Properties
```
first_name
last_name
email - auth login for user account
password - auth password for user account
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
Note: Password hash is not returned.

### Update user details
```
PUT /users/:id
- first_name
- last_name
- email
- phone_number
```
Note: Password updates are not supported at this point.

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

## Contacts

### Fields
```
first_name
last_name
email
phone_number - unique E164 formatted phone number for contact
external_id - optional external ID for contact
```

### Create a contact
```
POST /contacts
- first_name
- last_name
- email
- phone_number
- external_id
```

## Retrieve a contact
```
GET /contact/:id
```

### Update a contact
```
PUT /contacts/:id
- first_name
- last_name
- email
- phone_number
- external_id
```

## Contact Lists

### Fields
```
name - unique contact list name
```

### Create a contact list
```
POST /contactLists
- name
```

### Retrieve all contact lists
```
GET /contactLists
```

### Retrieve a specific contact list
```
GET /contactLists/:id
```

### Update a contact list
```
PUT /contactLists/:id
- name
```

### Add a contact to a contact list
```
POST /contactLists/:id/contacts
- contact_id
```

## Campaigns

### Fields
```
- name - internal name
- title - public title
- description - public description
- status - one of draft, active, pause or completed
- script_id - script to associate with the campaign
- contact_lists_id - contact list to associate with the campaign
```

### Create a campaign
```
POST /campaigns
- name
- title
- description
- status
- script_id
- contact_lists_id
```

### Retrieve all campaigns
```
GET /campaigns
```
