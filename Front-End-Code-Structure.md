# Folder Structure
>Current folder structure for client-side code
## Directory Layout

    public/src
    ├── actions
    ├── components
    │   ├── account
    │   ├── campaign
    │   ├── common
    │   ├── contact_list
    │   ├── question
    │   └── script
    ├── containers
    ├── helpers
    ├── reducers
    ├── index.jsx
    └── store.jsx

##### index.jsx
- app routing
##### store.jsx
- redux store
##### /actions
- keep actions related to model in one file
- e.g. admin_questions.jsx contains all actions related to questions in the admin view
##### /components
- make subfolders model-specific
- /common = stateless helper renders
##### /containers
- containers = connected to store
- e.g `ViewQuestionContainer` maps dispatch and state to props for the `ViewQuestion` component

##### /helpers
- helper methods, such as validation for forms
##### /reducers


### Component filename convention:
{action}_{model}.jsx
- e.g view_question.jsx, create_question.jsx, list_questions.jsx, edit_question.jsx
    