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

    Graphics* graphics;
    IStage* simpleGameStage;

public:

    SimpleGameApp()
    {
        this->windowHeight = 480;
        this->windowWidth = 640;
        this->appName = "Simple Game";

        this->graphics = new Graphics(this->windowWidth, this->windowHeight, this->appName);
    }

    ~SimpleGameApp()
    {
        delete this->graphics; 
    }

    Graphics* GetGraphics() override final
    {
        return this->graphics; 
    }
};

#endif // SIMPLE_GAME_APP_H
```

SimpleGameApp is a class which is basically responsible for providing a graphics implementation and inserting 'stages'.
We also provide an 'appName' (which is the title of the window) and the resolution. 
The base class IGameApp handles all the updating, coordinating and stuff like that so you don't have to worry about that. Don't forget that you have to clean up the graphics object you allocate here. 

We're still missing a few things from this class but we'll come back to it.  

Next we'll implement the stage, open up SimpleGameStage.h and add the following:

```
#ifndef SIMPLE_GAME_STAGE_H
#define SIMPLE_GAME_STAGE_H

#include "Game/IGameApp.h"
#include "Game/IStage.h"
#include "SimpleGame/SimpleGameAction.h"

class SimpleGameStage : public IStage
{
public:

    SimpleGameStage(IGameApp* gameApp) : 
    IStage(gameApp, new ComponentCollectionRepository, 
        new Physics(gameApp->GetGraphics()->WindowWidth(), gameApp->GetGraphics()->WindowHeight()) 
    )
    {
        this->InsertAction(new SimpleGameAction(this)); 
    }
    
    ~SimpleGameStage() {} 
    void Update() override final {}
};

#endif // SIMPLE_GAME_STAGE_H
```

Don't worry if your IDE complains about SimpleGameAction, we'll implement it next. 
What's going on here? The IStage interface which we're implementing requires that we pass in a few objects via the constructor (This isn't actually very safe - if there's an exception the class wont be constructed properly and you'll get a memory leak, this will get fixed in the near future). 

The only other thing we do in this class is to call InsertAction, an action is sort of like an entity in other game engines, however rather than storing any data it mostly just contains logic in fact the bulk of the game logic will go in Action classes. 

In order to understand the relationship between IGameApp, IStage and IAction. There should only be one IGameApp implementation which stores a number of Stages. Each stage in turn manages a number of actions. Imagine the Stages stored in a queue, IGameApp updates only the head of the queue and IStage in turn updates each IAction. Both IStage and IAction implementations are capable of popping and pushing to the stage queue. 



