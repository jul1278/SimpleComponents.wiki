## Still a Draft

This framework is in its early stages and probably likely to change a fair bit but I'll try and keep this documentation reasonably up to date. 

Getting started building something with the SimpleComponents frameworks is pretty straightforward - there's a dozen or so classes you should be aware of:

- IGameApp
- IGameStage
- IAction
- IGraphicsResource
- Component

### Components

### IGameStage
This is basically a distinct 'level' of your game. 
The SpaceGame demo included uses a stage for the menu screen and another stage for the actual gameplay.
Stages contain <b>actions</b>. 
 
### IAction
Actions roughly correspond to entities in other game engines. 
This is where the bulk of the game logic will go. 
Once per frame the Update() function of each Action is called, actions register themselves for certain events and respond synchronously when they occur.

The Action constructor will initialise a variety of components.  

### IGraphicsResource

 




