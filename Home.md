Data-Oriented/Component-Based 2D Game Engine

**Components** - GraphicsComponent, PhysicsComponent, etc 

**Entities** - Id along with a vector of components, this might be replaced by a vector of component id's

**Transforms** - Applies logic to a large collection/s of components

**Events** - Components, entities and transforms can subscribe/receive/generate events
avoiding messaging if possible 


