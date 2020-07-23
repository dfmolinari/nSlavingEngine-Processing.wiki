### What is it?

The LevelHandler will handle level selection and display.



### Method List

1. Loading a level by it's ID - `LevelHandler.loadLevel(int id)`
  * This method loads the level with the corresponding ID if it exists. If a matching level cannot be found it will result in an error.
  * Example usage:
```
LevelHandler.loadLevel(2);
```
2. Loading a level by it's name - `LevelHandler.loadLevel(String name)`
  * This method loads the level with the corresponding name if it exists. If a matching level cannot be fount it will result in an error.
  * Example usage:
```
LevelHandler.loadLevel("mainMenu");
```
3. Creating a new level - `LevelHandler.createLevel(LevelBlueprint b)`
  * This method will load the passed level to the level list.
  * Example usage:
```
LevelHandler.createLevel(new LevelBlueprint(0, "mainMenu", this));
```
```
LevelBlueprint b = new LevelBlueprint(0, "mainMenu", this));
LevelHandler.createLevel(b);
```
4. Displaying the level - `LevelHandler.displayLevel()`
  * Will display the currently selected level, usually called in processing's `draw` method so that it can be updated.
  * Example usage:
```
LevelHandler.displayLevel();
```
5. Retrieving the level ID - `LevelHandler.getCurrentLevelID()`
  * Will return the ID corresponding to the currently selected level.
  * Example usage:
```
//checking if on level 1
if(LevelHandler.getCurrentLevelID() == 1)
{
    //code...
}
```
6. Retrieving the level name - `LevelHandler.getCurrentLevelName()`
  * Will return the name corresponding to the currently selected level.
  * Example usage:
```
//checking if on level "mainMenu"
if(LevelHandler.getCurrentLevelID().equalsIgnoreCase("mainMenu"))
{
    //code...
}
```