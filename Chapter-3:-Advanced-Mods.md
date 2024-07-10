# Advanced Mods to Game Play
**Warning**: These modifications should occur if you're experienced with Java and understand how the game and engine deeply works. If you wrongly configure any of these settings, it may result in errors.

## Activerse Properties File

### What is `activerse.properties`?

The `activerse.properties` file is a configuration file used by the Activerse game engine to customize various aspects of the game's behavior and settings. It typically resides in the project directory and contains key-value pairs that define parameters such as frame rates, debug options, memory logging, and other configurations. These settings typically configure deep into the code, which allows you to modify key aspects of the game without risk of bricking the engine.

![properties file](https://github.com/knivier/Activerse/assets/104603427/094b0c5d-0cc7-4674-ab20-e9c85ce40dec)

### What can you exactly modify?

Currently, the following options are available to modify (v1.1): 

* Target Game FPS (int)
* Show Debug Button (t/f)
* logging (t/f)

Modifying target game FPS will result in a more fluid game but will also decrease frame times, causing your game to update much faster, and therfor, everything occur faster.

Modifying the debug button state simply modifies if it will show up or not. This may be desired if you want a cleaner look and/or don't require the debug button.

Having logging enabled shows MPS with a time stamp, alongside the FPS.

## `update()` method via World Subclasses

### What is the `update()` method?

The update() method  is a crucial part of the game loop responsible for updating the game's state. It typically includes readiness to implement logic to handle game physics, AI behaviors, player input, and other real-time updates required to progress the game's simulation. This method is called repeatedly, usually at fixed intervals (determined by the game's frame rate), to ensure smooth gameplay and accurate game logic execution.

![update() method](https://github.com/knivier/Activerse/assets/104603427/65dc1d97-6adf-4ebe-ac6a-4339ea70cfe0)

### What can I do with it?

You can modify deep game logic to change the world on a much deeper level. You can change resource management, debugging, event handling, physics, collisions and game state updates.

Currently, there isn't a recommended implementation.