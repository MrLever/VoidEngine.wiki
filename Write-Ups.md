# Table of Contents
1. The Message Bus
2. The Input System

***
## The Message Bus

### How Does It Work

---

## The Input Manager

The input manager does what it's name implies. It was the second major framework object we created, after game's message bus. 

### How Does It Work?
The input manager gets callbacks from the game's Window Manager. The Window Manager is a wrapper for GLFW, the windowing and input library I decided to use for the game. The Window Manager creates KeyboardInput objects to stop GLFW calls from snaking their way into the game's systems.

The KeyboardInput object currently contains strongly typed enumerations for the keyboard key and the keyboard key's state. It also contains an extension to the std namespace to instruct std containers how to hash KeyboardInput objects (since KeyboardInput is used as a key for an unordered map. 



