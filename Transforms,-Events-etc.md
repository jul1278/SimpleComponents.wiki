**EventHandlerMap <-> EventHandler -> ITransform -> Component**

**ITransform** applies game logic to component/components after being triggered by and event. 

**EventHandlers** receive particular events and 'trigger' a transform to occur and can also pass events back to the EventHandlerMap

**EventHandlerMap** passes Events to EventHandlers etc

`class EventMap`
`{`
`std::map<EventType, std::vector<EventHandler>> eventHandlerMap`
`std::queue<Event* event> eventQueue; `
`void QueueEvent(Event* event); `
`};`

`class EventHandler`
`{`
`std::vector<ITransform>`

`std::vector<Event>* PassEvent(Event* event)`
`};`

`class ITransform`
`{`
`std::vector<>`


`};`


This whole thing feels a bit too OO rather than DOD, not sure about it





