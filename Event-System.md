Clearly there are some 'EventHandlers' which want to respond to large vectors of components, eg, the MouseEventHandler, wants to receive large arrays of TransformComponents and ClickAbleComponents and determine which ClickAbleComponent/TransformComponent pairs should respond to particular mouse events, eg, MouseOver, MouseOn, MouseOff, MouseLeftButtonDown, MouseLeftButtonUp, etc etc. 

Other event handlers ideally just operate on a specific group of components (actually an entity), for example, some particular button logic might want to toggle another button when it receives a MouseClick event. 

Perhaps actually the first group should be called 'ComponentProcess' and the latter, 'EventHandler' 