# ThoughtFull

## Minimum Viable Product

ThoughtFull is a fullstack web application inspired by [EverNote][evernote].

[evernote]:https://evernote.com/

The end goal is to leverage React, Redux, Express, Node, & SQL to allow users to save notes with a 280 max char count in order to encourage the sharing of notes while not exceeding known character limits on social sharing platforms (namely Twitter).

Users notes are organized into:  
{ 💡 : ideas } (folders)  
&&   
{ 💭 : thoughts } (notes)    
as well as:  
{ 🏷 : tags }     

### MVP Goals
- [ ] Hosting
- [ ] New user account, login, and demo-user login
- [ ] Add, edit, save, & delete Ideas : 💡
- [ ] Add, edit, save, & delete Thoughts associated with Ideas : 💭
- [ ] 280 max char count limit enhanced with visual feedback and warning prompts when adding|editing Thought
- [ ] Add, edit, save, & delete Tags associated with Thoughts and Ideas : 🏷
- [ ] Search Ideas, Thoughts, & Tags
- [ ] Production README

## Design Docs
_TODO_
- [X] [Wireframes][wireframes]
- [X] [Component Hierarchy][components]
- [X] [DB Schema][schema]
- [X] [API Endpoints & Routes][api]
- [X] [Sample State][state] 
- [X] [Implementation Timeframe][timeframe]

[wireframes]: wireframes
[components]: components
[schema]: schema
[api]: api
[state]: state
[timeframe]:#implementation-timeframe

## Implementation Timeframe
### Phase 1: Setup (1 day)
__Objective__: Have a Seeded Database with working routes  
- [ ] SQL/Postgres  
- [ ] Node/Express  

### Phase 2: Account Creation (1 day)
__Objective__: Have the ability to signup, login, logout, and use demo account  
- [ ] authentication stuff  

### Phase 3: Notes: Ideas & Thoughts (2 days)
__Objective__: Have the ability to add, edit, save, & delete ideas & thoughts  
- [ ] forms  
- [ ] react components  
- [ ] 280 max char count function  

### Phase 4: Notes: Tags (1 day)
__Objective__: Have the ability to add, edit, save, & delete tags 
- [ ] forms  
- [ ] react components  

### Phase 5: SearchBar (1 day)
__Objective__: Have the ability to search tags, ideas, & thoughts 
- [ ] forms  
- [ ] react components  

### BONUS Phase: Rich Text Editor & Twitter Integration (3 days)
__Objective__: enhance the user experience with a rich text editor & tweet button
- [ ] draft.js or something similar 
- [ ] rich text editor plugins
- [ ] share thoughts via twitter links