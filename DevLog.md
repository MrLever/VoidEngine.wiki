# Devlog 2 (8/18/19)
Sprint 4 (Cygni) concluded this week. It ran two extra weeks over it's intended end date because I did not plan for time spent moving into a new apartment. 

The major focus of this sprint was the configuration system. The major engine systems (Input, Audio, and Rendering) now have access to:
* The game's active resource manager
* The game's active threadpool/job submission system
* Facilities for loading configuration files from main memory.

These major systems now inherit from an interface called "Configurable". The configurable interface makes it easy the implementing class to configure itself, and for owning systems to swap configuration files at runtime.

The next sprint is focused on bringing the gameplay framework online and finishing the input system. The work slated addresses basic definitions for Entities, Player Controllers, and the game's notion of space and time.

It's gonna be rough.

Nic

***

# Devlog 1 (7/16/19)
Yesterday was the end of the first organized sprint for SuperVoid, Makemake. The goal for the sprint was to build some foundational utilities of the Void engine.

The major tasks of the sprint included:
1. Redraft the engine's design based on insights from Jason Gregory's [Game Engine Architecture, 3rd edition](https://www.gameenginebook.com/)
2. Making a thread pool / job system
3. Create a resource manager
4. Create a configuration manager
5. Restructure the core engine systems (Input, Rendering, Audio, and the Gameplay framework) to depend on 2, 3, and 4
6. Finish the first draft of the Input System
7. Finish the first draft of the Vector implementations (the linear algebra kind not the C++ kind) in the math library

I only managed to accomplish the first three items in that list, which is disappointing and concerning. It is my hope to get the engine in some semblance of a working order by August 26th, which is about 6 weeks (3 sprints) away.

I'm not confident that's going to happen, but I'm gonna have to try.

Sprint 4 (Cthonian) starts today. It will include all the splashed items from Makemake, as well as tasks to start building the Renderer.

