# A better look at our Example

Lets dive deep into our [Example](https://github.com/FancyJavaStuff/TransferGrid/tree/master/src/main/java/Example). We're going to take a look at the Object, its variable aswell as how they are defined.
We will start with our Object, or well, its declaration in [Main](https://github.com/FancyJavaStuff/TransferGrid/blob/master/src/main/java/Example/ExampleMain.java).  The declaration is very basic:

```
ExampleObject exampleObject = new ExampleObject();
```

If we take a look at [ExampleObject](https://github.com/FancyJavaStuff/TransferGrid/blob/master/src/main/java/Example/ExampleObject.java) itself now, we can see that we call its constructor which sets a value.

```
public ExampleObject() {
    super("ExampleName");
    data = new ExampleDataObject(8090, "127.0.0.1", "hello\n");
}
```

The [ExampleObject](https://github.com/FancyJavaStuff/TransferGrid/blob/master/src/main/java/Example/ExampleObject.java) also contains other, pre-defined variables:

```
public class ExampleObject extends ExampleParentObject {

    @TransferGrid
    private String functionName = "testFunction";

    @TransferGrid
    private int number = 20;

    @TransferGrid(options = {"you", "are", "nice"})
    private String choiceForYou = "you";

    @TransferGrid(fieldtype = TransferGrid.Fieldtype.TEXT_AREA)
    private String textArea;

    @TransferGrid
    private ExampleEnum option = ExampleEnum.FULL;
    
    @TransferGrid
    private ExampleDataObject data;

    @TransferGrid(editable = false)
    private String uneditableForYou = "blocked";
```

Those variables, aswell as the one defined in the constructor, will end up generating this Grid:

[[https://github.com/FancyJavaStuff/TransferGrid/blob/master/pictures/GeneratedGrid_v1_5_2_wiki_1.png]]

Lets compare our annotations to the nodes they generated.

***

[[https://github.com/FancyJavaStuff/TransferGrid/blob/master/pictures/GeneratedGrid_v1_5_2_wiki_3.png]]

As we can see, TransferGrid generates the correct nodes for:
String -> turns into a Label and a TextField where the user can input a value
int -> turns into a Label and a Spinner with []() to go with it.

The thrid option is special. It looks like this:
```
@TransferGrid(options = {"you", "are", "nice"})
private String choiceForYou = "you";
```

`TransferGrid` has several special annotation options. You can use `options = {}` to create a ComboBox that gives the user those items to pick from. This annotation also enables you to have a starting value different from the options. If you want to give the user information, you can give it something like `choiceForYou = "Pick a choice!"`.

***

The next part of the code looks like this:
```
@TransferGrid(fieldtype = TransferGrid.Fieldtype.TEXT_AREA)
private String textArea;

@TransferGrid
private ExampleEnum option = ExampleEnum.FULL;
```

Which translates into the following grid:
[[https://github.com/FancyJavaStuff/TransferGrid/blob/master/pictures/GeneratedGrid_v_1_5_2_wiki_4.png]]

As we can see we have now used another annotation option of `@TransferGrid`. The option `(fieldtype = TransferGrid.Fieldtype.TEXT_AREA)` can be used to turn the input Node into a TextArea instead of a TextField.


Further down we have a special case of a ComboBox without the `(options = {})` annotation.
This is due to TransferGrid recognizing that the variable is an ENUM. Due to this, it generates an automatic ComboBox for all avaliable values. 








#### [<- Previous Page: Example of TransferGrid in Action](https://github.com/FancyJavaStuff/TransferGrid/wiki/Example-of-TransferGrid-in-Action) | [Next Page: A better look at our Example ->](https://github.com/FancyJavaStuff/TransferGrid/wiki/A-better-look-at-our-Example)
