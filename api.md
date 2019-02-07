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

## Frontend Routes

* "/" => landing
* "/signup" => form
* "/login" => form
* "/search" => during search
* "/biz/business_id" => business page
* "/map/business_id" => map view for directions
* "/biz_user_photos" => add photo for a business
* "/users/:userId" => user profile
* "/reviews/:reviewId/edit" => to edit a review"
* "/reviews/new" => make a new review
* "/biz/photos/new" => add a new photo
