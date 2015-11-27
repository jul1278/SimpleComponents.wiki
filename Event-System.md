
The event system will ideally solve the issue of inter-component communication, here's the current 'plan' based on a simple case of 'clickable' entities, eg, buttons, selectable units in rts etc.


**EventHandlers** contain game logic which triggers in response to an event, **EventHandler**s can also generate **Events**.

**EventMap** maps **EventHandler**s to **EventTypes** and passes **Events** to **EventHandler**s and asks them to process 





