
#### Using the Dungeon Generator, and how it works.

While an actual game is still somewhat missing. For the most part, the foundation of the dungeon generator is finished, the only thing left to do is add more item variety to populate the dungeon with, and names and descriptors for them as well! Also, while probably not the most polished thing in the world, it works well enough. But I definitely won't recommend using it for anything too serious at this point in the development. This guide is just for for the sake of documentation, and if anyone wants to demo it :3

Be forewarned, the whole thing is built as an [Entity Component System](https://en.wikipedia.org/wiki/Entity%E2%80%93component%E2%80%93system) so if you're unfamilliar with how that works, try and learn! or not.

-----

If you do want to try out the dungeon generator, the important files are 

[world.py](https://github.com/Firetryer/TextRougelike/blob/master/bin/world.py) - Its where the entities are stored.

[factory.py](https://github.com/Firetryer/TextRougelike/blob/master/bin/factory.py) - Important helper functions that create objects / entities from the json files and generates names and descriptions for them as well.

[dungeon_creator.py](https://github.com/Firetryer/TextRougelike/blob/master/bin/dungeon_creator.py) - Contains the algorithm that randomly generates a maze using [the depth first search](https://en.wikipedia.org/wiki/Maze_generation_algorithm) algorithm. It also generates random loot and items to store in the different rooms.

[components.json](https://github.com/Firetryer/TextRougelike/blob/master/bin/data/components.json) - There are no objects or instances of monsters and items here, we use an entity component system, so entities are just a collection of components bound together by an entity_id.

[archetype.json](https://github.com/Firetryer/TextRougelike/blob/master/bin/data/archetype.json) - The closest thing to an object class you'll see here, this file is used as a template for various entities in the dungeon. The ```None``` properties mean, use the component defaults. Otherwise you can edit it as you want.

[descriptors.json](https://github.com/Firetryer/TextRougelike/blob/master/bin/data/descriptors.json) - A bunch of Names and Descriptors that the factory Class uses to add descriptions to the things in the dungeon. Most of which were generated from [this site]( http://www.fantasynamegenerators.com/)

[entity_stats.json](https://github.com/Firetryer/TextRougelike/blob/master/bin/data/entity_stats.json) - A bunch of base stats for future use. Not really implemented yet as of right now.

-----

##### How to use it
In your program, create an instance of Dungeon_Creator (from the dungeon_creator file), and then call its ```create_dungeon(floors)``` with floors being how many floors you want in the dungeon! After its done generating, call the Dungeon_Creators ```get_world()``` function to get the important world instance that you'll be accessing often.

##### A Visualization / Example of the format:
```world``` instance will have a property called ```WORLD``` which holds all the data of the dungeon and the things in it. [Example](https://github.com/Firetryer/TextRougelike/blob/master/bin/data/data.json). 

As an example of how one navigates this, lets create a door. In a text game, what does a door need? In this game at least, all it needs is a descriptor component and a transition component. 

```The descriptor component``` contains two fields: name, and desc. Since this is a text game most entities will have the descriptor component to describe what it looks like, and what its name is. If this were a graphical game we would use an image component that has a property that links to an image file.

```The transition component``` contains one field: target. The target is the entity_id of the room this door leads to.

Now in the WORLD dictionary located in the world instance. Each component will have its own dictionary that stores the components of its type.

Now lets create that door from earlier, we call the factories ```door_creator()``` function and it returns an entity id of the door and adds to the WORLD dict. An example lets say that the doors id is ```100``` and the id of the next room is 8. What it would look like in the WORLD dict is:
```
{
    "descriptor": {
        "100" : {
            "name" : "A Door"
            "desc" : "A doory door"
        }
    "transition": {
        "100" : {
            "target" : 8
        }
    }
}
```
If we want to get the description of the door we do ```world.WORLD['descriptor'][ent_id]['desc']```