
## Problem which is solved by Observer Pattern:

* we need one part of our application updated with the status of some other part of the application. 
* One way to do this is to have the receiver part repeatedly check the sender for updates but this approach has two main problems. 
* First, it takes up a lot of CPU time to check the new status and second, depending on the interval we are checking for change we might not get the updates "immediately".

## When to use the Observer Pattern :

* If we have requirement that if particular object change its state and on depending upon this changes some or group of objects **automatically change their state** 
* we need to implement observer pattern it will **reduce coupling between objects**.

* Use the Observer pattern in any of the following situations:
    * When an abstraction has two aspects, one dependent on the other. Encapsulating these aspects in separate objects lets you vary and reuse them independently.
    * When a change to one object requires changing others, and you don’t know how many objects need to be changed.
    * When an object should be able to notify other objects without making assumptions about who these objects are. In other words, you don’t want these objects tightly coupled.

Read more: https://javarevisited.blogspot.com/2011/12/observer-design-pattern-java-example.html#ixzz5LjhJ0c3m

## Real world explanation of Observer pattern : 
* **Company** updates all its **shareholders** for any decision or any change in policy of company
* Here _Company_ is **Subject** and _Shareholders_ are **Observers**, 
* **Company** notifies all its **Shareholders** or **Observer**.

**References :**

    https://www.javacodegeeks.com/2015/09/observer-design-pattern.html
    https://javarevisited.blogspot.com/2011/12/observer-design-pattern-java-example.html#ixzz5LjYvWCjb


