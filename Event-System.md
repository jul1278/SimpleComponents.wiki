
The event system will ideally solve the issue of inter-component communication, here's the current 'plan' based on a simple case of 'clickable' entities, eg, buttons, selectable units in rts etc.


**EventHandlers** contain game logic which triggers in response to an event, **EventHandler**s can also generate **Events**.

**EventMap** maps **EventHandler**s to **EventTypes** and passes **Events** to **EventHandler**s and asks them to process 


Here's a small case study, suppose we want a button, a button entity requires (in the very least) a transform component (position/orientation), a clickable component (TODO: less awkward name) so as to respond to mouse click events and probably a graphics component so we can see it (not if you want it to be hidden). 


simpleButtonEntity->AddComponent(new GraphicsComponent(...));  

simpleButtonEntity->AddComponent(new TransformComponent(...));  
 
simpleButtonEntity->AddComponent(new ClickableComponent(...));  
 
 
simpleClickHandler->AddEntity(simpleButtonEntity);  

eventMap->HookEventHandler(simpleClickHandler);  
 

... some time later, when the mouse is clicked ... 

eventMap->QueueEvent(mouseClickEvent);  

simpleButtonClickHandler->HandleEvent(mouseClickEvent);  


Next issue is how do we trigger logic particular to that button? eg starting a new game, killing another entity etc?






