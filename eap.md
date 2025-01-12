# EAP: Architecture Specification and Prototype

To transform how movie and TV enthusiasts discover information, share news, and connect with one another, aiming to become the largest collaborative platform for entertainment lovers to engage and stay updated with the latest entertainment news.

## A7: Web Resources Specification

This artifact outlines the development of a web API,  including the required resources, their attributes, and the corresponding JSON response structures. It describes the API's key functionalities, offering a clear and structured guide to its implementation and usage.

### 1. Overview

| Modules | Description |
|---------|-------------|
| M01: Authentication  | Web resources associated with user authentication and registration, with features such as login/logout and registration |
| M02: Profile Management  | Web resources associated with managing user profiles, including features like viewing, editing, and updating personal information |
| M03: Content Management  | Web resources for managing news and comments, including creating, viewing, editing, and deleting content |
| M04: Search  |  Web resources for enabling search functionality, including features like exact match search, full-text search, and displaying search results |
| M05: Administration  | Web resources for managing users (e.g., deleting or blocking users), editing or deleting content, and managing reports |
| M06: Favorites, Tags, Follow and Notifications  | Web resources for managing user interactions with content, including features for adding favorites, tagging content, following users or tags, and receiving notifications |
| M07: Static Pages  | Web resources for static content, such as contact us, about and faq pages |


### 2. Permissions

| Identifier | Name | Description |
|------------|------|-------------|
| PUB | Public | An unauthenticated user |
| USR | User | An authenticated user |
| OWN | Owner| The owner of information, for example, news items, comments and profiles |
| ADM | Administrator | A Platform administrator |    


### 3. OpenAPI Specification

This section includes: [NewsHub OpenAPI Specification](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24142/-/blob/main/docs/a7_openapi.yaml)

```yaml
openapi: 3.0.0

info:
 version: '1.0'
 title: 'NewsHub Web API'
 description: 'Web Resources Specification (A7) for NewsHub'

servers:
- url: http://lbaw.fe.up.pt
  description: Production server

externalDocs:
  description: Find more info here.
  url: https://gitlab.up.pt/lbaw/lbaw2425/lbaw24142/-/wikis/eap

tags:
  - name: 'M01: Authentication'
  - name: 'M02: Profile Management'
  - name: 'M03: Content Management'
  - name: 'M04: Search'
  - name: 'M05: Administration'
  - name: 'M06: Favorites, Tags, Follow and Notifications'
  - name: 'M7: Static Pages'

paths:

  /login:
    get:
      operationId: R101
      summary: 'R101: Login Form'
      description: 'Provide login form. Access: PUB'
      tags:
        - 'M01: Authentication'

      responses:
        '200':
          description: 'Ok. Show log-in UI'
  
    post:
      operationId: R102
      summary: 'R102: Login Action'
      description: 'Processes the login form submission. Access: PUB'
      tags:
        - 'M01: Authentication'

      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                email:
                  type: string
                  format: email
                password:
                  type: string
              required:
                - email
                - password
        
      responses:
        '302':
          description: 'Redirect after processing the login credentials.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful authentication. Redirect to news feed.'
                  value: '/'
                302Error:
                  description: 'Failed authentication. Redirect to login form.'
                  value: '/login'


  /logout:
    post:
      operationId: R103
      summary: 'R103: Logout Action'
      description: 'Logout the current authenticated user. Access: USR, ADM'
      tags:
        - 'M01: Authentication'

      responses:
        '302':
          description: 'Redirect after processing logout.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful logout. Redirect to login form.'
                  value: '/login'


  /register:
    get:
      operationId: R104
      summary: 'R104: Register Form'
      description: 'Provide new user registration form. Access: PUB'
      tags:
        - 'M01: Authentication'

      responses:
        '200':
          description: 'Ok. Show sign-up UI'

    post:
      operationId: R105
      summary: 'R105: Register Action'
      description: 'Processes the new user registration form submission. Access: PUB'
      tags:
        - 'M01: Authentication'

      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                name:
                  type: string
                email:
                  type: string
                  format: email
                password:
                  type: string
                image:
                  type: string
              required:
                - name
                - email
                - password

      responses:
        '302':
          description: 'Redirect after processing the new user information.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful authentication. Redirect to login form.'
                  value: '/login'
                302Failure:
                  description: 'Failed authentication. Redirect to register form.'
                  value: '/register'


  /users/{id}:
      get:
        operationId: R201
        summary: 'R201: View User Profile'
        description: 'Show the individual user profile. Access: USR, ADM'
        tags:
          - 'M02: Profile Management'

        parameters:
          - in: path
            name: id
            schema:
              type: integer
            required: true
        
        responses:
          '200':
            description: 'Ok. Show view profile UI.'
      
      put:
        operationId: R202
        summary: 'R202: Update User Profile Action'
        description: 'Processes the user profile edit form submission. Access: OWN, ADM'
        tags:
          - 'M02: Profile Management'

        parameters:
          - in: path
            name: id
            schema:
              type: integer
            required: true

        requestBody:
          required: true
          content:
            application/x-www-form-urlencoded:
              schema:
                type: object
                properties:
                  name:
                    type: string
                  email:
                    type: string
                    format: email
                  password:
                    type: string
                  image:
                    type: string
                required:
                  - name
                  - email
                  - password
                  - image

        responses:
          '302':
            description: 'Redirect after processing the user profile information.'
            headers:
              Location:
                schema:
                  type: string
                examples:
                  302Success:
                    description: 'Successful profile update. Redirect to view profile.'
                    value: '/users/{id}'
                  302Failure:
                    description: 'Failed profile update. Redirect to edit profile.'
                    value: '/users/{id}/edit'
    

  /users/{id}/edit:
      get:
        operationId: R203
        summary: 'R203: Edit User Profile Form'
        description: 'Provide user profile edit form. Access: OWN, ADM'
        tags:
          - 'M02: Profile Management'

        parameters:
          - in: path
            name: id
            schema:
              type: integer
            required: true
        
        responses:
          '200':
            description: 'Ok. Show edit profile UI.'


  /:
    get:
      operationId: R301
      summary: 'R301: View News Feed'
      description: 'Show the news feed. Access: PUB, USR, ADM'
      tags:
        - 'M03: Content Management'

      responses:
        '200':
          description: 'Ok. Show news feed UI.'


  /news:
    post:
      operationId: R302
      summary: 'R302: Create News Item Action'
      description: 'Processes the news creation form submission. Access: USR, ADM'
      tags:
        - 'M03: Content Management'

      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                content:
                  type: string
                image:
                  type: string
              required:
                - content

      responses:
        '302':
          description: 'Redirect after processing the news creation.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful news item creation. Redirect to news feed.'
                  value: '/'
                302Failure:
                  description: 'Failed news item creation. Redirect to news feed.'
                  value: '/' 


  /news/{id}:
    get:
      operationId: R303
      summary: 'R303: View News Item'
      description: 'Show the individual news item. Access: PUB, USR, ADM'
      tags:
        - 'M03: Content Management'

      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true

      responses:
        '200':
          description: 'Ok. Show News item UI.'  
      
    put:
      operationId: R304
      summary: 'R304: Update News Item Action'
      description: 'Processes the news item edit form submission. Access: OWN, ADM'
      tags:
        - 'M03: Content Management'

      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true

      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                content:
                  type: string
                image:
                  type: string
              required:
                - content
                - image

      responses:
        '302':
          description: 'Redirect after processing the news item information.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful news update. Redirect to view news.'
                  value: '/news/{id}'
                302Failure:
                  description: 'Failed news update. Redirect to edit news.'
                  value: '/news/{id}/edit'
    
    delete:
      operationId: R305
      summary: 'R305: Delete News Item Action'
      description: 'Deletes the news item. Access: OWN, ADM'
      tags:
        - 'M03: Content Management'

      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true

      responses:
        '302':
          description: 'Redirect after processing the news item deletion.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful news item deletion. Redirect to news feed.'
                  value: '/'
                302Failure:
                  description: 'Failed news item deletion. Redirect to view news.'
                  value: '/news/{id}'


  /api/news:
      get:
        operationId: R401
        summary: 'R401: Search News API'
        description: 'Searches for news and returns the results as JSON. Access: PUB, USR, ADM.'

        tags: 
          - 'M04: Search'

        parameters:
          - in: query
            name: query
            description: String to use for full-text search
            schema:
              type: string
            required: false
          - in: query
            name: tag
            description: News tag
            schema:
              type: string
            required: false
        
        responses:
          '200':
            description: Success
            content:
              application/json:
                schema:
                  type: array
                  items:
                    type: object
                    properties:
                      id:
                        type: string
                      content:
                        type: string
                      published_date:
                        type: string
                      author_id:
                        type: string
                      image_id:
                        type: string
                  example:
                    - id: 1
                      content: Will “Stranger Things” end with a movie? Latest rumors inside
                      published_date: 2024-01-02 12:00:00
                      author_id: 3
                      image_id: 3
                    - id: 15
                      content: The secret behind the success of "Stranger Things" and its fan base
                      published_date: 2024-01-03 16:00:00
                      author_id: 3
                      image_id: 3


  /api/comments:
    get:
      operationId: R402
      summary: 'R402: Search Comments API'
      description: 'Searches for comments and returns the results as JSON. Access: PUB, USR, ADM.'

      tags: 
        - 'M04: Search'
      
      parameters:
        - in: query
          name: query
          description: String to use for full-text search
          schema:
            type: string
          required: false

      responses:
        '200':
          description: 'Success'
          content:
            application/json:
              schema:
                type: array
                items:
                  type: object
                  properties:
                    id:
                      type: string
                    content:
                      type: string
                    published_date:
                      type: string
                    news_id:
                      type: string
                    author_id:
                      type: string
                    img_id:
                      type: string
                example:
                  - id: 1
                    content: I don’t think anything will ever beat "Stranger Things." I hope they do something amazing for the last season!
                    published_date: 2021-06-01
                    news_id: 11
                    author_id: 2
                    img_id: 1
                  - id: 2
                    content: I feel like Stranger Things is getting better and better every season. Let’s see if they can top it!
                    published_date: 2021-06-02
                    news_id: 11
                    author_id: 3
                    img_id: 2


  /search/users:
    get:
      operationId: R403
      summary: 'R403: Search Users'
      description: 'Searches for comments and returns the results as JSON. Access: PUB, USR, ADM.'

      tags: 
        - 'M04: Search'
      
      parameters:
        - in: query
          name: query
          description: String to use for username search
          schema:
            type: string
          required: false

      responses:
        '200':
          description: 'Ok. Show search users UI'
        

  /admin/{id}:
    get:
      operationId: R501
      summary: 'R501: View Adm Profile'
      description: 'Show the individual adm profile. Access: ADM'
      tags:
        - 'M05: Administration'  

      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true

      responses:
        '200':
          description: 'Ok. Show view profile UI.'

    put:
      operationId: R502
      summary: 'R502: Update Adm Profile Action'
      description: 'Processes the adm profile edit form submission. Access: OWN'
      tags:
        - 'M05: Administration'

      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true

      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                name:
                  type: string
                email:
                  type: string
                  format: email
                password:
                  type: string
                image:
                  type: string
              required:
                - name
                - email
                - password
                - image

      responses:
        '302':
          description: 'Redirect after processing the adm profile information.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful profile update. Redirect to view profile.'
                  value: '/adms/{id}'
                302Failure:
                  description: 'Failed profile update. Redirect to edit profile.'
                  value: '/adms/{id}/edit'


  /admin/{id}/edit:
    get:
      operationId: R503
      summary: 'R503: Edit Adm Profile Form'
      description: 'Provide adm profile edit form. Access: OWN'
      tags:
        - 'M05: Administration'

      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true

      responses:
        '200':
          description: 'Ok. Show adm edit profile UI.'


  admin/users:
    get:
      operationId: R504
      summary: 'R504: View Users Account Administration'
      description: 'Show the users account list. Access: ADM'
      tags:
        - 'M05: Administration'

      responses:
        '200':
          description: 'Ok. Show users account administration UI.' 

    post:
      operationId: R505
      summary: 'R505: Create User Account Action'
      description: 'Processes the new user creation form submission. Access: ADM'
      tags:
        - 'M05: Administration'

      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                name:
                  type: string
                email:
                  type: string
                  format: email
                password:
                  type: string
                image:
                  type: string
              required:
                - name
                - email
                - password

      responses:
        '302':
          description: 'Redirect after processing the new user information.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful creation. Redirect to users account administration.'
                  value: '/adm/users'
                302Failure:
                  description: 'Failed creation. Redirect to users creation form.'
                  value: '/adm/users/create'

```

---


## A8: Vertical prototype

The Vertical Prototype incorporates the implementation of key features to validate the proposed architecture, ensuring its functionality and alignment with the system's design objectives.

### 1. Implemented Features

#### 1.1. Implemented User Stories

| User Story reference | Name                   | Priority                   | Description                   |
| -------------------- | ---------------------- | -------------------------- | ----------------------------- |
|  US01                 | Top News Feed | High | As a User, I want to access the top news feed, so that I can stay informed about the most important news. |
|  US02                 | See News Item | High | As a User, I want to see a news item, so that I can focus on one specific news that captures my attention.  |
|  US08                 | Login | High | As a Visitor, I want to authenticate into the system, so that I can access privileged information and features. |
|  US09                 | Sign-up | High | As a Visitor, I want to register in the system, so that I can create my own account and be able to authenticate myself. |
|  US10                 | Profile | High | As a Collaborator, I want to view and edit my profile, so that I can manage my personal information. |
| US11                 | User News Feed | High | As a Collaborator, I want to view user news feeds, so that I can know other users better and engage with their interests and contributions. |
|  US12                 | Create News Item | High | As a Collaborator, I want to create a news item, so that I can share valuable information with others in the community. |
|   US13                 | News Item Details  | High | As a Collaborator, I want to view the news item details, so that I can gain a comprehensive understanding of the news.  |
|  US14                 | Other Users' Profiles | High | As a Collaborator, I want to view other users' profiles, so that I can gather information about who I am connecting with. |
|  US15                 | Logout | High | As a Collaborator, I want to logout from my account, so that I can ensure my account is secure and prevent unauthorized access. |
|  US30                 | Manage News Item | High | As a News Author, I want to manage my news items by editing or deleting them, so that I can ensure my news is accurate and relevant. |
|  US32                 | Administer User Account | High | As an Administrator, I want to search for, view, edit, or create accounts, so that I can administrate users account as needed to maintain a well- functioning system. |


#### 1.2. Implemented Web Resources

**Module M01:** Authentication  

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R101: Login Form | GET /login |
| R102: Login Action | POST /login |
| R103: Logout Action | POST /logout |
| R104: Register Form | GET /register |
| R105: Register Action | POST /register |

**Module M02:** Profile Management  

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R201: View User Profile | GET /users/{id} |
| R202: Update User Profile Action | PUT /users/{id} |
| R203: Edit User Profile Form | GET /users/{id}/edit |

**Module M03:** Content Management  

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R301: View News Feed | GET / |
| R302: Create News Item Action | POST /news |
| R303: View News Item | GET /news/{id} |
| R304: Update News Item Action | PUT /news/{id} |
| R305: Delete News Item Action | DELETE /news/{id} |

**Module M04:** Search

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R401: Search News API | GET /api/news |
| R402: Search Comments API | GET /api/comments |
| R403: Search Users | GET /search/user |

**Module M05:** Administration  

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R504: View Users Account Administration | GET /admin/users |
| R505: Create User Account Action| POST /admin/users |


### 2. Prototype

The prototype Docker image is available at GitLab's Registry Container and can be run with:

```
docker run -d --name lbaw24142 -p 8001:80 gitlab.up.pt:5050/lbaw/lbaw2425/lbaw24142
```
The application will be available at http://localhost:8001

Credentials: 

* Regular User: email: movie_buff91@example.com / password: 123456

* Admin User: email: carlos@example.com / password: adm123
  
The submitted version of the code is available at https://gitlab.up.pt/lbaw/lbaw2425/lbaw24142

---

## Revision history

No changes have been made.

***
GROUP24142, 20/11/2024

* Raphael Moragas Dias Taveira Gonçalves, up202103338@up.pt
* João Victor Botelho Duarte, up202102361@up.pt
* Luiz Henrique Mamede Queiroz, up202102362@up.pt
* Victor Duarte Frauzino Lima de Matos, up202102358@up.pt (Editor)