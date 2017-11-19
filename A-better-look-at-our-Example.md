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



***


Now we come to the interesting part. 
If you have custom Objects, that you want to be able to display & edit, TransferGrid can handle it(v.1.5+)! Lets take a look at what we have:

Here we declared the object:  
```
@TransferGrid
private ExampleDataObject data;
```

Here, we give it values:  
```
public ExampleObject() {
    super("ExampleName");
    data = new ExampleDataObject(8090, "127.0.0.1", "hello\n");
}
```

And this is the [ExampleDataObject](https://github.com/FancyJavaStuff/TransferGrid/blob/master/src/main/java/Example/ExampleDataObject.java) itself:
```
public class ExampleDataObject {

    @TransferGrid
    private int port = 1010;
    @TransferGrid
    private String ip = "192.168.0.1";
    @TransferGrid
    private String message = "Hello";

    public ExampleDataObject(int port, String ip, String message) {
        this.port = port;
        this.ip = ip;
        this.message = message;
    }
```

As we can see, we had to use `@TransferGrid` on the declaration itself, aswell as in the Object. This way you can still determine which value the user can edit and which he cannot.

The end result is the following:  
[[https://github.com/FancyJavaStuff/TransferGrid/blob/master/pictures/GeneratedGrid_v_1_5_2_wiki_5.png]]

As we can see, TransferGrid creates a separator before the Object. This makes it easier to destingiush. It also gives a single Label to name it, which comes from the class containing the object itself. After all internal variables of `ExampleDataObject` have been transformed, TransferGrid inserts another separator.


***


The TransferGrid goes on trough the `ExampleObject`and turns:  
```
@TransferGrid(editable = false)
private String uneditableForYou = "blocked";
```

Into an uneditable value:
[[https://github.com/FancyJavaStuff/TransferGrid/blob/master/pictures/GeneratedGrid_v_1_5_2_wiki_6.png]]

Below the uneditable value we have another variable that is not defined in [ExampleObject](). This variable belongs to the class `ExampleObject` inherits, [ExampleParentObject](https://github.com/FancyJavaStuff/TransferGrid/blob/master/src/main/java/Example/ExampleParentObject.java). All defined variables in a superclass will be included, as long as they have the right annotation.


***


Apart from all functions we have seen, TransferGrid contains 2 more functions. Let's take another look at [Main](https://github.com/FancyJavaStuff/TransferGrid/blob/master/src/main/java/Example/ExampleMain.java). 
```
ReflectorGrid reflectorGrid = new ReflectorGrid();
reflectorGrid.setFieldNamingStrategy(DefaultFieldNamingStrategy.SPLIT_TO_CAPITALIZED_WORDS);
reflectorGrid.setLabelDisplayOrder(LabelDisplayOrder.SIDE_BY_SIDE);
```

As you can see, we defined a new ReflectorGrid(). Afterwards, we set different options:

**DefaultFieldNamingStrategy**
This gives us the choice of how the variable names will turn out in the TransferGrid. 
With the option **SPLIT_TO_CAPITALIZED_WORDS**, `choiceForYou`turns into `Choice For You`.
With the option **VERBATIM**, the name stays as it is.

**LabelDisplayOrder**
This determines how the Grid is generated. Instead of trying to explain it with word, I'll let images speak for themself.
Above everything was with the option **SIDE_BY_SIDE**, and below we have the same generated grid with the option **ABOVE_FIELD**:  
[[https://github.com/FancyJavaStuff/TransferGrid/blob/master/pictures/GeneratedGrid_v1_5_2_wiki_6.png]]



***

The class `ReflectorGrid` has some very different options for customizing the Grid. 
Firstly, to generate a grid, you use this function:  
```
GridPane gridPane = reflectorGrid.transfromIntoGrid(exampleObject);
```

As you can see it returns a gridPane you can then adapt to your GUI. If you are not happy with the width of the input fields, you can use the following function to give define a NodeWidthLimit:   

```
setNodeWidthLimit(double limit)
```
If, for any reason, you change the NodeWidthLimit after generating the Grid, you can use the following function to redo the grid:  
```
redoGrid();
```

If you want to change the object for the grid, you just need to call:   
```
transfromIntoGrid(Object object);
```
This will redo the grid with the same Object.




#### [<- Previous Page: Example of TransferGrid in Action](https://github.com/FancyJavaStuff/TransferGrid/wiki/Example-of-TransferGrid-in-Action) | [Next Page: A better look at our Example ->](https://github.com/FancyJavaStuff/TransferGrid/wiki/A-better-look-at-our-Example)





