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
* Member variables are Pascal Case, preceded by **s_** or **m_** depending on whether they are static or not.
  * ex. m_Asteroids
* Non-member Static variables are Pascal Case, preceded by s_ 
* Non-member variables are camelCase

# Const Correctness
Mark variables as const aggressively. It clearly documents and enforces mutability of data at runtime.