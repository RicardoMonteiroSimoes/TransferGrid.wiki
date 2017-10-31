# Documentation

## `package ch.rs.reflectorgrid`

## `public class ReflectorGrid`

This class is used in conjunction with Transfergrid.java and enables a user to generate a GridPane with labels and TextFields/ComboBoxes/TextAreas for variables used in an Object. This also supports variables from inhereted classes, aswell as private variables.

In its current version, this class supports the following variable types: <b>int, String, boolean, double, float</b>

If your variable is not in here, the class will not be able to set it.



Please make sure you know the possibilities that @Transfergrid enables, before letting the end user change variables he is not supposed to.

This class uses the JavaFX GridPane and due to the way it is built, you only need one class to generate a Grid. If the object changes to another object you want to show the Variables of, you can just call turnObjectIntoGrid() again. Due to the nature of JavaFX it will automaticly update the Grid on your GUI.

 * **Author:** Ricardo Daniel Monteiro Simoes

## `private GridPane grid = new GridPane()`

The GridPane that will get actualizied whenever you call turnObjectIntoGrid. This way we update the grid according to the new object.

## `private Object gridObject = new Object()`

This object is the one we give with turnObjectIntoGrid(). It is needed to set the field when using the TextFields etc.

## `fields.addAll(Arrays.asList(object.getClass().getDeclaredFields()))`

This part checks for declared fields, including the ones in the superclasses. Due to the nature of this function, unless a variable is Tagged with @Transfergrid, it will not get used in the generation of the grid, but will still be added to the field list.

## `public void setSideBySide()`

Changes the generation method of the Grid to Side by Side. Example: Label | Field Label | Field

## `public void setAboveEach()`

Changes the generation method of the Grid to Above eachother. Example: Label Field Label Field

## `public void setNodeWidthLimit(double limit)`

Manually set your own limit to how wide TextInputs can get. Standard is set to 300. <b>This does not change the Width of an already generated Grid! Call turnObjectIntoGrid() again to generate with the new Width!</b>

 * **Parameters:** `limit` — 