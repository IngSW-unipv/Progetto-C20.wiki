## Layered architecture graphic (Obsolete):
![ArchitetturaaStrati](https://user-images.githubusercontent.com/62259407/115570560-81cb4380-a2be-11eb-9259-026ebfcb6c9e.png)

A layered architecture was chosen for this project:
* The GUI layer takes care of the graphics part of the game, what the players can see.
* The domain logic layer takes care of all the computational parts of the game, what is hidden from the player.

## New Architecture:

The graphic part of the project is controlled using the method "Render()", while the logical part is controlled using the method "Tick()".
Those methods are implemented in every class that need to display his image on the screen.

