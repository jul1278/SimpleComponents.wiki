# Data-Oriented/Component-Based 2D Game Engine

**Components** - GraphicsComponent, PhysicsComponent, etc, toying between having more or less 'game logic' inside these, would be nice to keep these as just the 'stores' of the basic data which some corresponding logic would be applied to. 

Basically the main issue atm is to figure out a reasonable way to apply logic to components, in a few situations:

1. Many individual components all of the same type, logic applied independently, 
  eg a bunch of timers all getting incremented.

2. Many individual components of different types, logic applied requires data from multiple components
  eg gravitational force, requires mass component and distance to other mass (position component)

3. Few individual components, logic applied independently
  eg, user presses arrow key and character moves,

4. Few components of different types, logic applied to multiple
  eg, Wizard character heals self, requires data from SpellComponent and HealthComponent. Maybe. 

**Entities** - Id along with a vector of components, this might be replaced by a vector of component id's

**Transforms** - Applies logic to a large collection/s of components

Events - Components, entities and transforms can subscribe/receive/generate events
avoiding messaging if possible 


