## API Endpoints

### SESSION:
 ``` 
GET /api/session  => login  

DELETE /api/session => logout
```  

### USERS:
```
POST /api/users => add new user 

GET /api/users/:id => get user stats
 
PATCH /api/users/:id => update user info 

DELETE /api/users/:id => delete user 

GET /api/users/:id/unit/:id/skills/:id/quests/:id

```  

### UNITS:
```
GET /api/units => get all units

GET /api/units/users/:id => get all user unit info

PATCH /api/units/:id/users/:id => update user id info
```  

### SKILLS:
```
GET /api/skills => get all skills

GET /api/skills/users/:id => get all user skills info

```  

### QUESTS:
```
GET /api/skills => get all skills

GET /api/skills/users/:id => get all user skills info

```  

### CHAPTERS:
```
GET /api/skills => get all skills

GET /api/skills/users/:id => get all user skills info

```  

### LESSONS:
```
GET /api/lesson/:id - get lesson data
POST /api/lesson/:id - post lesson completion
```  

## Routes

```
/        => landing
/new     => form
/login   => form
/logout  => form
```
```
/units
=> profile & unit tech tree
```
```
/:unit_name/skills
=> skill tree 
```
```
/:unit_name/:skill_name/quests
=> quests 
```
```
/:unit_name/:skill_name/:quest_name/:chapter_name
=> quest chapter 
```
```
/:unit_name/:skill_name/:quest_name/:chapter_name/lesson
=> quest chapter lesson 
```