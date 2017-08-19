## Functional requirements
* Space simulation leaned towards Aurora4x
* Usage of a lot of appealing charts, tables and (maybe) graphs
* Written for Windows only (no multi platform)
* Support for English only (en-US)
* Planet development (mines, ressources (a lot), factories, defenses,...) 
* Extraterrestrial Mining (Asteroids, planets, wrecks ...)
* System generators (Planets, Moons, Asteroids...)
* Ship battles (Internal modules, weapons, armor, shield,...)
* Challenge: Ships have sides with armors, components (front, back, left, right, center)
* Ship designer
* Several weapon designs (Lasers, rockets, torpedoes, Bullets, EMP,...)
* Component designer
* Challenge: Computer opponents

## Quality Requirements
* (Heavy) usage of Unit testing
* Response times < 100ms for user interface
* Game engine fully decoupled from View

## Architectural
* Written in C# using WPF for Views
* ECS based
* VVM for the views with updating System
* Create a Game enginge that does not know about the view
* Try NUnit for unit tests
* Decision on Database (?) (Arrays, SQL Database, ...)
* Decision on Save File Format (?) (XML, JSON)
* Challenge: Create architecture that supports mutliple in-game languages
