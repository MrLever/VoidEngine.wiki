# Class Organization

For each level of protection, the classes members should be organized from top to bottom as:
1. Constructors/Destructors
1. Functions
1. Member variables

**The only exception is public member variables, which should be placed above public Constructors and Destructors**

# Naming Conventions
* All type names are Pascal Case
  * ex. AsteroidEmitter
* Function Names are Pascal Case
  * ex. EmitAsteroids(args..)
* Member variables are camelCase, preceded by **m_** or **s_** depending on whether they are static or not.
  * ex. m_Asteroids
* Non-member Static variables are Pascal Case, preceded by s_ 

# Const Correctness
For the love of god, use const when things are const. It documents and enforces the nature of variable mutability