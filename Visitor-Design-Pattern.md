## What is the Visitor Pattern

* The Observer Pattern is a kind of behavior pattern which has used to manage algorithms, relationships and responsibilities between object
* The Observer Pattern is used when we have to perform an operation on a group of similar kind of Objects
* With the help of visitor pattern, we can move the operational logic from the objects to another class.
* Visitor lets you define a new operation without changing the classes of the elements on which it operates.

## There are four participants in the Observer pattern:
* **Visitor **
    * **An Interface which defines Visit operation**. 
    * This is the core of visitor pattern. 
    * It defines a Visit operation for each type of **Concreate Element** in the object structure.
* **ConcreateVisitor **
    * **Implements the operations defined in the Visitor interface**.
* **ElementBase **
    * It is an **Abstract/Interface** which defines **Accept operation** that **takes the visitor as an argument**.
* **ConcreateElement **
    * **These types implements Accept method of Element interface**.


## When to use the Observer Pattern :

* We want to define new operations without changing the model at each time because the model doesn’t change often while operations change frequently.
* we want to have an extensible model that allow client classes to define their behaviors with their own classes.
* we don’t want to implement the logic in each subclass as that would explode common logic in multiple classes and so in multiple places.
* New operations have to be added without change in object structure
* We need a double dispatch.

### The visitor pattern is only useful
    * If the interface you want implemented is rather static and doesn't change a lot.
    * If all types are known in advance, i.e. at design time all objects must be known.

### Visitor implements the following design principals
    * Separation of Concern 
        * multiple aspects/concerns are separated to multiple other classes, 
        * as it encourages cleaner code and code re-usability
        * also code is more testable
    * Single Responsibility Principle
        * An object should have almost one responsibility. 
        * Unrelated behaviors must be separated from it to another class.
    * Open Close Principle
        * as if, we want to extend an object behavior, the original source code is not altered
### Benefits of Visitor implementations are
    * Separate the behavior of data structure from them
    * It solve Double Dispatch problem which are rarely faced but has important impact.


## Real world explanation of Observer pattern :

* Think of a **Shopping cart** where we can add different type of **items (Elements)**, 
* when we click on checkout button, it calculates the total amount to be paid. 
* Now we can have the calculation logic in item classes or we can move out this logic to another class using visitor pattern


## Problem which is solved by Observer Pattern:

* Many distinct and unrelated operations need to be performed on node objects.
* You want to avoid "polluting" the node classes with these operations. 


    **references : **

    https://www.javacodegeeks.com/2013/08/visitor-design-pattern-in-java-example-tutorial.html
    https://dzone.com/articles/design-patterns-visitor
    https://sourcemaking.com/design_patterns/visitor
    https://stackoverflow.com/questions/255214/when-should-i-use-the-visitor-design-pattern  
    https://www.codeproject.com/Articles/872151/Visitor-Pattern-ReExplained
