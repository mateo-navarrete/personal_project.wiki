## Functional Component Hierarchy
* Root  
  * App  
    * SideBar  
    * Main

## Components
### /
* HomeStatusBar
* AuthFormContainer
  * AuthForm
* CardsContainer
* CardsList
* CardItem
* IdeasContainer
* IdeasList
* IdeaItem
* ThoughtsContainer
* ThoughtsList
* ThoughtItem
* SearchBarContainer
* SearchBar
* SearchForm
* Button


## Routes

Routes | details
-|-
``` / ``` | [ login ]
``` /new ``` | [ add new user form ] 
``` /login ``` | [ user login form ] 
``` /logout ``` | [ user logout ]
``` /ideas ``` | [ user ideas view ] 
``` /ideas/:id ``` | [ user specific idea view ] 
``` /thoughts ``` | [ user thoughts view ] 
``` /thoughts/:id ``` | [ user specific thought view ]  
``` /tags ``` | [ user tags view ] 