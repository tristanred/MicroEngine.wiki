# Game Engine object system overview

The game engine is a runtime system where games can play. The games are represented as a collection of GameModules. How GameModule instances link back between themselves are what makes a game flow. The game classes need at least one GameModule instance but the rest can be customized however the programmer wants.

The game can create objects like sprites, text instances and other utilities to accelerate game development. The game objects combined with the runtime system allows someone to create a working game with very little effort.

# Creating Objects

There are multiple ways of creating game objects. Each way of creating objects is a little different. Going from creating objects in an automatically managed way to less managed.

The GameEngine is the ultimate source of all game objects. Because of the Abstract Graphical Layer, most of the game objects might be abstract interfaces to more specific graphic classes using SDL, OpenGL or DirectX. All these objects are abstracted away from the rest of the engine and it is the role of the GameEngine to decide how to manage those objects. Only the GameEngine knows how to create the game objects. The advantages of this way is that the GameEngine uses services like the cache layer and others to optimize the creation. Unfortunately the caller may need to go through several levels to hit the game engine pointer and the returned objects won't be linked to any GameModule.

The GameModule can create game objects too. The GameModule has a bunch of wrapper methods that forward the call to the GameEngine and links the objects appropriately for the module. This method is more managed than with the GameEngine because the creation methods can be overridden by the game's GameModule implementation, the objects can be handled in a game specific way. This methods has the advantages of the GameEngine's optimization. The specific implementation of the game module must remember to forward the calls to the GameEngine though.

The last way is to create objects manually through the GameEngine, initialize them and link them in the GameEngine. This methods is not yet implemented but will allow callers to create objects quickly without going through hoops. This seems easy but the objects will need to be correctly setup or they won't work. It can be useful to create easy instances and skipping cache layers.

# Game Engine types

Type names usually start with A to indicate that they are Abstract classes. They are pure virtual classes so they cannot be instanced by themselves. Backing classes must be provided in the form a collection of classes using a specific renderer or platform library. For example the engine uses the SDL library so a class ASprite will be instanced by a backing class of SDLSprite. The specific library classes are NEVER used from anywhere in the engine or from the game. It is the role of the AbstractFactory to create the types and the AbstractFactory is owned by GameEngine. That's why the GameEngine is the only entity that can return game object instances.

## Graphical types
Sprites (ASprite)

Text (AText)

Textures (ATexture)

Fonts (AFont)

## Platform types
Mouse (AMouse)

Keyboard (AKeyboard)

Platform interface (APlatform)

## Modules

GameModule

## Core & Support types
Texture Repository

Abstract Factory


