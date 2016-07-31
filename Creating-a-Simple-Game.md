To start off, clone the latest code and follow the build instructions in the readme. Make sure the tests complete successfully. In this tutorial I'll walk through the process of creating a simple 'game' with a character who can walk around. Later on after we've got the basics down, we'll add some more interesting features.

## Create Directory/Files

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

## GameApp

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

## GameStage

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

In order to understand the relationship between IGameApp, IStage and IAction. There should only be one IGameApp implementation which stores a number of Stages. Each stage in turn manages a number of actions. Imagine the Stages stored in a queue, IGameApp updates only the head of the queue and IStage in turn updates each IAction. Both IStage and IAction implementations are capable of popping and pushing to the stage queue. Hopefully this will become clearer as we actually work with the queue. 

What are the objects we new up and pass to IStage? gameApp is simply a pointer to the parent SimpleGameApp. ComponentCollectionRepository and Physics are pretty important objects which you'll do a lot of work with. 

##Rendering Stuff

We're actually getting pretty close to being able to render something, we'll get around to working with actions later so comment out the line calling InsertAction().

Inside the constructor add the following line

```
auto componentCollectionRepository = this->GetComponentCollectionRepository();
auto graphics = this->GetGraphics();
``` 

We got a local pointer to the ComponentCollectionRepository and to the Graphics object. 
Now let's render some stuff. First we'll create some text and some shapes. Again inside the constructor:

```
auto textResourceId = graphics->AddGraphicsResource(new TextGraphicsResource("Hello World!", 25, Color(Color::Blue)));
```

Here we've created a 'TextGraphicsResource' and asked our graphics object to store it and give us back and Id number to access it by. A GraphicsResource is *not* a component. In the constructor we've passed in arguments to specify the text, the size of the text and the color. 

However we can't draw our text without also creating a few components which tell the TextGraphicsResource where to render itself. So, Add the following code:

```
auto transformComponent = componentCollectionRepository->NewComponent<TransformComponent>();
auto graphicsComponent = componentCollectionRepository->NewComponent<GraphicsComponent>(); 
```

What this code is doing is asking the ComponentCollectionRepository (like a big database of components) to allocate us some components, we've created a TransformComponent and a GraphicsComponent. 

In our simple 'game' we need the TransformComponent so we can tell the renderer where to draw the TextGraphicsResource we created earlier and the GraphicsComponent basically links the TextGraphicsResource with a TransfromComponent. TextGraphicsResource is an implementation of IGraphicsResource which specifies the following function: 

```
virtual void Render(SDL_Renderer*, TransformComponent*) = 0; 
```

What this means is that the GraphicsResource is actually independent of the Components required to draw it, so, if you have a bunch of entities that all the look the same you can render them with the same GraphicsComponent just by passing in different TransformComponents. 

Connect everything up with the following code:

```
transformComponent->position = Vector2D(320.0f, 240.0f); 
graphicsComponent->transformComponentId = transformComponent->Id
graphicsComponent->resourceId =  textResourceId; 
```

Here we've given the TransformComponent a position however we could also assign a scale and an orientation if we wanted to. We've also used the GraphicsComponent to connect the TextGraphicsResource to the TransformComponent. Behind the scenes the renderer will look at the GraphicsComponent and grab the correct TransformComponent and GraphicsResource and render.

There's only one more bit we have to do to render, inside the Update() function, add the following code:

```
auto componentCollectionRepository = this->GetComponentCollectionRepository();
auto graphics = this->GetGraphics();

auto graphicsComponents = componentCollectionRepository->Select<GraphicsComponent>();
auto transformComponents = componentCollectionRepository->Select<TransformComponent>();

graphics->Clear();
graphics->UpdateGraphics(graphicsComponents, transformComponents); 
graphics->Present();
```

So how does this work? First, just like before we're getting pointers to the ComponentCollectionRepository and Graphics. 
Then we're querying the ComponentCollectionRepository for components of type 'GraphicsComponent' and then of type 'TransformComponent' we then pass those to Graphics. Making sure to clear and present the graphics. Inside UpdateGraphics() we iterate through the graphicsComponents matching up an IGraphicsResource and a TransformComponent and rendering the IGraphicsResource with the TransformComponent (as described a few paragraphs up).

Now we should be able to compile and run the program, before we can do that we need one more bit of code, go main.cpp and add the following inside the main() function

make sure to #include "SimpleGame/SimpleGameApp.h"

```
SimpleGameApp simpleGameApp;
simpleGameApp.Run();

return 0;
```

if everything works correctly we should see a blank screen with the text "Hello World!" written in blue in the middle of the screen. 


  

 








