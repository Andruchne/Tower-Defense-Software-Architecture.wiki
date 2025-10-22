# Description
This project was created in the context of a study module called "Software Architecture", using the Unity Engine. Goal of this course was to create a Tower Defense game, implementing different systems to seperate responsibilites. As such, design patterns such as observer pattern, event bus, next to singletons were used. The game was to be flexible, reusable, and readable, with enough error tolerance implemented. This wiki will provide a short overview of what functionality was implemented through which manner.

# Waves & Levels
To easily be able to create new levels from scratch, scriptable objects were used. The wave scriptable object would hold information about what type of enemy would be spawned, in which order, and in what amount. The level on the other hand, holds data about the order of waves, their total amount, as well as what interval they use, when spawning each of the enemies per wave.

<img width="630" height="443" alt="image" src="https://github.com/user-attachments/assets/c815a5ef-b345-49f8-9a25-fcd8a7f8c7a6" /> 
<img width="638" height="257" alt="image" src="https://github.com/user-attachments/assets/5565fafe-3e16-454d-b1ac-4deb18eaba24" />

# Towers
To easily be able to be able to create new towers, a TowerInfo scriptable object was created. Inside, you are able to tweak how many tiers the tower has and what stats it has. By creating and assigning prefabs holding the tower model, it is also possible to easily switch and tweak what the tower itself looks like for each tier. Additionally, an AttackType scriptable object makes it possible to tweak the projectile fired.

<img width="814" height="271" alt="image" src="https://github.com/user-attachments/assets/183d5e80-3c1a-452a-9cfb-bc0fa8bde5de" />
<img width="814" height="158" alt="image" src="https://github.com/user-attachments/assets/5b0cceff-2002-4a01-80a2-4004d0bee8d1" />

# Event Bus & Observer Pattern
To decouple code and simplify communication between scripts, an Event Bus was implemented. It was mainly used to announce important in-game events, such as the level starting/fininishing, the player gaining gold, or the timer during the break being initiated. Additionally, an observer pattern was used for nested UI components, since they had access to references, which made them able to listen to individual events, defined within scripts.

<img width="1713" height="523" alt="image" src="https://github.com/user-attachments/assets/c64fe9f9-cebc-49cc-b2da-ea81af9384c3" />
<img width="511" height="88" alt="image" src="https://github.com/user-attachments/assets/90bdc45e-0dd1-44bb-9824-06e4b116d3df" />
<img width="580" height="200" alt="image" src="https://github.com/user-attachments/assets/41d66146-4e4a-4114-8bf8-bc5bd368c364" />

# Reusable Scripts & Components
Things like towers and enemies are very similar to one another. As such, the enemy script is reused for every enemy, as is the tower script for each tower. The models would be replaced by prefabs, and stats by changing the exposed variables. Similar is done for the projectiles which the towers use, tweaking values on a script and replacing a prefab model. Another reusable script added was the health component, allowing healthbars to be shown for any object. Right now, this health component is primarily used for enemies.

<img width="611" height="329" alt="image" src="https://github.com/user-attachments/assets/80860922-9142-47ad-bfef-bccdadeb90f5" />
<img width="608" height="296" alt="image" src="https://github.com/user-attachments/assets/370c5ea5-d5b9-4a54-8c15-3a704f0df6dd" />

# Game Manager (Singleton)
A Game Manager was also implemented. As singleton, it would provide accessibility for general functions such as scene loading and timer actions. This simplified the process of handling the game loop.

<img width="819" height="108" alt="image" src="https://github.com/user-attachments/assets/1e4f9f9d-08a0-41ae-b6e1-793b6a3ec928" />


# Sounds
To be able to easily tweak any sound, adding randomized pitch, volume transitioning, and playing different random sounds, the custom script SoundPlayer was added. It was used as manager for an audio source instance, managing all values related to such features.

<img width="808" height="257" alt="image" src="https://github.com/user-attachments/assets/dba3762a-cc1d-4c1a-974d-6db099a093ff" />

# UML Diagram
To have an overview of the classes implemented, as well as how they communicate with each other, a UML Diagram was created. Clicking the following link will download the PDF of this diagram:
[Software Architecture.pdf](https://github.com/user-attachments/files/23058669/UML.pdf)
