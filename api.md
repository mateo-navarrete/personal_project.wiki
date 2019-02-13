## API Endpoints

### session:
API endpoint | details
-|-
 ``` GET /api/session ```  | [ login ]   
 ``` DELETE /api/session ``` | [ logout ] 

### users:
API endpoint | details
-|-
``` POST /api/users ``` | [ add new user ]
``` GET /api/users/:id ``` | [ get user ]
``` PATCH /api/users/:id ``` | [ edit user ]
``` DELETE /api/users/:id ``` | [ delete user ]

### ideas:
API endpoint | details
-|-
``` POST /api/ideas ``` | [ add new idea ]
``` GET /api/users/:id/ideas ``` | [ get ideas ]
``` PATCH /api/ideas/:id ``` | [ edit idea ]
``` DELETE /api/users/:id/ideas/:id ``` | [ delete idea ]

### thoughts:
API endpoint | details
-|-
``` POST /api/thoughts ``` | [ add new thought ]
``` GET /api/ideas/:id/thoughts ``` | [ get thoughts ]
``` PATCH /api/thoughts/:id ``` | [ edit thought ]
``` DELETE /api/ideas/:id/thoughts/:id ``` | [ delete thought ]

### tags:
API endpoint | details
-|-
``` POST /api/thoughts/:id/tags ``` | [ add new tag ]
``` GET /api/users/:id/tags/:id ``` | [ get tag ]
``` PATCH /api/thoughts/:id/tags/:id ``` | [ edit tag ]
``` DELETE /api/thoughts/:id/tags/:id ``` | [ delete tag ]