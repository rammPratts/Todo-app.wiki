## To-do Api 
Hello! This is a To-do api made with NodeJS. This project is part of [The Complete Node.js Developer Course](https://www.udemy.com/the-complete-nodejs-developer-course-2/) made by [Andrew Mead](https://www.udemy.com/user/andrewmead/).
The code was written while watching the course, creating a full API with testing.
## Features
This is a simple To-do api. You can create, get, delete and update your To-dos, which will be saved in a MongoDB database. In order to create and get todos, you have to create a user, as the api requires authentication.
Postman is recommended to try the api.
## Routes

 - GET /todos
**Requires authentication**
Lists all todos associated to your account

- GET /todos/{{id}}
**Requires authentication**
Lists a specific todo associated to your account. Requires to insert the desired todo's id instead of {{id}}

- POST /todos
**Requires authentication**
Posts a todo. Necessary body data: text (JSON). Example:  

       {
        "text": "This is a todo"
        }

- DELETE /todos/{{id}}
 **Requires authentication**
Deletes a specific todo associated to your account. Requires to insert the desired todo's id instead of {{id}}.

- PATCH /todos/{{id}}
**Requires authentication**
Updates a todo associated to your account. Requires to insert the desired todo's id instead of {{id}}.
Text and completed status can be modified. Example:

       {
        "text": "This is an updated todo",
        "completed": true
        }

- POST /users/signup
Creates a new user. Email and password (6 characters minimum) are needed. Example:

       {
        "email": "example@example.com",
        "password": "hello123"
        }
- GET /users/me
**Requires authentication**
Sends back the current user that is logged in.

- POST /users/login
Logs in. Requires email and password of an existent user.

- DELETE /users/logout
**Requires authentication**
Logs out. Will automatically detect current user's token and will log out.

- DELETE /users/user
**Requires authentication**
Deletes a user. Will automatically detect current user's token and is required to send the user's password as body data.

## Authentication
Authtentication is done with JSON Web Tokens. A token is generated to each user everytime they login. It is required to pass this token as a header for the routes that require authentication.  Header name is "x-auth".

## What has been added to the original code?
The main feature is the DELETE /users/user route. It was coded apart from the course, using what I learnt from it. Also, the testing of the route was added.
Minor changes to the route names were made as well, in order to make them more clear.