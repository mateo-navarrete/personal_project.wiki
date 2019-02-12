## Functional Component Hierarchy
* Root  
  * App  
    * StatusBar  
    * Main

## Components
### /
* HomeStatusBar
* AuthFormContainer
  * AuthForm

### /units
* UserStatusBar
* UnitCard 

### /:unit_name/skills
* UnitStatusBar
* SkillCard

### /:unit_name/:skill_name/quests
* SkillStatusBar
* QuestCard

### /:unit_name/:skill_name/:quest_name/:chapter_name
* QuestStatusBar
* ProgressNodesList
  * ProgressNodeItem
* ChapterCard
* RoundButton

### /:unit_name/:skill_name/:quest_name/:chapter_name/lesson
* LessonCard
* RadioGroup
  * RadioButton
* FeedbackOverlay

### Utils
* BlockButton
* CardNodeConnecter
* ItemContainer
* ProgressBar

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