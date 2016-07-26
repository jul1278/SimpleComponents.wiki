To start off, clone the latest code and follow the build instructions in the readme. Make sure the tests complete successfully. In this tutorial I'll walk through the process of creating a simple 'game' with a character who can walk around. Later on after we've got the basics down, we'll add some more interesting features.

The first thing we'll do is create some folders to keep our code and resources organised 
Beneath the SimpleComponents directory create the following:

```
Headers/SimpleGame/
Source/SimpleGame/
Resources/SimpleGame/ 
```

Next we'll add a few files under Headers/SimpleGame/:

```
SimpleGameApp.h
SimpleGameStage.h
SimpleGameAction.h
```

Start by opening up SimpleGameApp.h and add the following code:

```
#ifndef SIMPLE_GAME_APP_H
#define SIMPLE_GAME_APP_H

#include "Game/IGameApp.h"
#include "Components/ComponentCollectionRepository.h"

class SimpleGameApp : public IGameApp
{
	int windowHeight;
	int windowWidth;
	std::string appName;

	SDLEventCollector* sdlEventCollector;
	Graphics* graphics;
	ComponentCollectionRepository* componentCollectionRepository; 

public:

	SimpleGameApp()
	{
	}


	~SimpleGameApp()
	{
		delete this->componentCollectionRepository;
	}

	Graphics* GetGraphics() override final
	{
		return this->graphics; 
	}
};

#endif // SIMPLE_GAME_APP_H
```



