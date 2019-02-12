## API Endpoints

### session:
 ``` 
GET /api/session
[ login ]   

DELETE /api/session
[ logout ] 
```  

### users:
```
POST /api/users
[ add new user ]

GET /api/users/:id
[ get user ]
 
PATCH /api/users/:id
[ edit user ]

DELETE /api/users/:id
[ delete user ]
```  

### ideas:
```
POST /api/ideas
[ add new idea ]

GET /api/ideas
[ get ideas ]
 
PATCH /api/ideas/:id
[ edit idea ]

DELETE /api/ideas/:id
[ delete idea ]
```  

### thoughts:
```
POST /api/thoughts
[ add new thought ]

GET /api/thoughts
[ get thoughts ]
 
PATCH /api/thoughts/:id
[ edit thought ]

DELETE /api/thoughts/:id
[ delete thought ]
```  

### tags:
```
POST /api/tags
[ add new tag ]

GET /api/tags/:id
[ get tag ]
 
PATCH /api/tags/:id
[ edit tag ]

DELETE /api/tags/:id
[ delete tag ]
```  

## Routes

```
/        
[ login ]

/new     
[ add new user form ] 

/login   
[ user login form ] 

/logout  
[ user logout ]

```
```
/ideas
[ user ideas view ] 

/ideas/:id
[ user specific idea view ] 
```
```
/thoughts
[ user thoughts view ] 

/thoughts/:id
[ user specific thought view ] 
```