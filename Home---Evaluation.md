## Update - 10/07/2016

Placeholder: write about performance (cache layer idea)

## Update - 04/07/2016

the first two problems on the list below have more or less been solved. Now using component ID's to link components (hard to delete components) and entity ID's to associate groups of components (hard to find 'parent' of a component). I was somewhat worried that this would lead to slower performance but it does not seem to have. Of course as I haven't been measuring performance, this is hard to be sure of. I have added an issue to develop performance logging tests. 

# Simple Components

Since I seem to have run into a few problems on the Components project it looks like I might have to do a bit of re-write of at least of some sections. The following is a summary of what worked (briefly) and what didn't (more detail). I'm trying to use the issues section for work item/bug tracking so I'm going to put this here for now.

- ~~hard to delete components~~
- ~~hard (not efficient) to find the parent of a component~~
- hard to draw complex things which evolve/change over time
- No (obvious) way to create a "catch all" generic event handler methods (take IEventArgs* as an argument)
- Can't dynamically bind to events at runtime
- not using reference counted pointers


## ComponentRepository v2

component ids vs component pointers

### Storing Pointers
+ easy to get the child component
+ faster
- have to do null checks every where or risk nullptrs
- can't move components around because the pointers will break
- higher coupling

### Id Components
+ low coupling
+ Can move component memory around (eg vector resize)
- overhead to get the child component
