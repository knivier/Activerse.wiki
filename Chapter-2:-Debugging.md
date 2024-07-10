# Built in Debugging!

## Debug Information

### What and how can I debug in Activerse?
The easiest way to debug in Activerse is by enabling the debug button in `activerse.properties` (by default it should be enabled, see Chapter 3 for more information). Once this is enabled, whenever you start a new instance of Activerse (by running Main), a "debug" button will appear. 

![image](https://github.com/knivier/Activerse/assets/104603427/4e82f6b7-a39e-49bb-94b7-4a478370373d)

When you click this button, the following information should show up:
* Current FPS w/target FPS
* Memory Per Second (MPS or in v1.1.0, MUPS)
* Any present actors w/collision state & location
* Loaded images 
* Current playing sounds
* Current keys pressed

You can use this information to debug anything in the program that may be causing issues. The debug menu will not show error messages if you have syntax errors, these should be caught at compile time or run time (depending on the error) and will display on the terminal you run the program in.

## Using different debug information

### Using FPS

If you have many objects loaded into the screen, lots of audio playing, loops or other situations where you think frames may be dropping, you can check the current FPS in-game via the debug menu.

### Using MPS 

Introduced in v1.1, MPS or Memory Per Second shows you the state of RAM being used every second in megabytes. If you wish, via the `activerse.properties` file, you may enable the logging feature which will write the MPS with the time before it.

You may see negative numbers sometimes in MPS and this is due to the JVM automatic garbage collector, helping manage your memory.

Your MPS can be used with FPS to diagnose memory leaks in the  program, unstable or inefficient code, and other things related.

### Using loaded Actors w/Collision States

You can check if your actor has indeed loaded into the world via the loaded actor information, which shows the actors location (pixel-wise) and if they are colliding with another actor or not. This can be useful in game sense when your actors may not be performing the actions you wish.

### Using loaded images & video 

This information is really only useful when you don't see your image or hear your audio and want to make sure the file has been loaded in and playing.

### Using current keys pressed

This information is only useful if you're tinkering with the `KeyboardInfo.java` class inside the ActiverseEngine package (not recommended). If you're pressing a key and it's not being detected, something has gone wrong inside that class.

## Logging
### How can I enable logging?

Your logging file should look like this by default.

![properties file](https://github.com/knivier/Activerse/assets/104603427/751773e1-4ad0-4b99-b2b5-666995f5faa1)

To enable logging, just change the false value beside logging to true. 

### What information is displayed?

When you start, `logs.log` should look like this (v1.2.2 Logging Reform):

![new logs img](https://github.com/knivier/Activerse/assets/104603427/68439e04-0567-4a0c-ba63-3031f7b08e52)

As previously discussed, MPS is the memory changes per second. Alongside that, the FPS is logged. The format is as shown below:

**Session Time (X) | Date (YYYY-MM-DD) Time (XX24H:MM:SS) | MPS: X.XX MB/s @ FPS: X target@ X**

This information is the same that would be shown in the debug menu, but it provides a timeline which may be helpful in certain scenarios.
