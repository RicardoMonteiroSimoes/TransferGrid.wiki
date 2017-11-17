# TransferGrid

Do you want to do turn this mess:

```
public class ExampleObject extends ExampleParentObject {

    private String functionName = "testFunction";
    private int number = 20;
    private String choiceForYou = "you";
       private final String choiceOne = "you";
       private final String choiceTwo = "are";
       private final String choiceThree = "nice";

    private String textAreaForNotes;
    private ExampleEnum option = ExampleEnum.FULL;
    private ExampleDataObject data;
    private String uneditableForYou = "blocked";
```

Into this...:

[[https://github.com/FancyJavaStuff/TransferGrid/blob/master/pictures/GeneratedGrid_v1_5_0.png]]

...without endless amounts of GUI coding and in a generic way that works for all your Objects? I might have the right thing for you!

Presenting a library that turns, without much additional work, any object into a JavaFX GridPane with additional (optional ofcourse) editable Fields. This library is supposed to save time whilst constructing a GUI to interact with your objects.

This library can handle it all (or atleast all use cases I had until now...). Now, after this shortish write down, lets continue on to the next page.

#### [<- Previous Page: Home](https://github.com/FancyJavaStuff/TransferGrid/wiki) | [Next Page: Example of TransferGrid in Action ->](https://github.com/FancyJavaStuff/TransferGrid/wiki/Example-of-TransferGrid-in-Action)