
The event system will ideally solve the issue of inter-component communication, here's the current 'plan' based on a simple case of 'clickable' entities, eg, buttons, selectable units in rts etc.


**EventHandlers** contain game logic which triggers in response to an event, **EventHandler**s can also generate **Events**.

**EventMap** maps **EventHandler**s to **EventTypes** and passes **Events** to **EventHandler**s and asks them to process 


Here's a small case study, suppose we want a button, a button entity requires (in the very least) a transform component (position/orientation), a clickable component (TODO: less awkward name) so as to respond to mouse click events and probably a graphics component so we can see it (not if you want it to be hidden). 


_simpleButtonEntity->AddComponent(new GraphicsComponent(...));_  

_simpleButtonEntity->AddComponent(new TransformComponent(...));_  
 
_simpleButtonEntity->AddComponent(new ClickableComponent(...));_   
 
 
_simpleButtonClickHandler->AddEntity(simpleButtonEntity);_  

_eventMap->HookEventHandler(simpleClickHandler);_  
 

... some time later, when the mouse is clicked ... 

_eventMap->QueueEvent(mouseClickEvent);_

_simpleButtonClickHandler->HandleEvent(mouseClickEvent);_


Next issue is how do we trigger logic particular to that button? eg starting a new game, killing another entity etc?






