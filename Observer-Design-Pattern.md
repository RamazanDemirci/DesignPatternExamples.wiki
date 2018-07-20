## What is the Observer Pattern
* The Observer Pattern is a kind of behavior pattern which is concerned with the assignment of responsibilities between objects. 
* The behavior patterns characterize complex control flows that are difficult to follow at run-time. 
* They shift your focus away from the flow of control to let you concentrate just on the way objects are interconnected.
* The Observer Pattern defines a one-to-many dependency between objects so that when one object changes state, all its dependents are notified and updated automatically.
* The key objects in this pattern are subject and observer.
* A subject may have any number of dependent observers.
* All observers are notified whenever the subject undergoes a change in its state.

* The other way to understand the Observer Pattern is the way Publisher-Subscriber relationship works.
* Let’s assume for example that you subscribe to a magazine for your favorite sports or fashion magazine.
* Whenever a new issue is published, it gets delivered to you. 
* If you unsubscribe from it when you don’t want the magazine anymore, it will not get delivered to you. 
* But the publisher continues to work as before, since there are other people who are also subscribed to that particular magazine.

### There are four participants in the Observer pattern:

* **Subject**, 
    * which is used to register **observers**. 
    * Objects use this interface to register as observers and also to remove themselves from being observers.
* **Observer**, 
    * Observer defines an updating interface for objects that should be notified of changes in a subject. 
    * All observers need to implement the Observer interface. 
    * This interface has a method **update()** , which gets called when the Subject’s state changes.
* **ConcreteSubject**, 
    * ConcreteSubject stores the state of interest to ConcreteObserver objects. 
    * It sends a notification to its observers when its state changes. 
    * A concrete subject always implements the Subject interface. 
    * The notifyObservers() method is used to update all the current observers whenever the state changes.
* **ConcreateObserver**, 
    * ConcreateObserver maintains a reference to a ConcreteSubject object
    * ConcreateObserver implements the Observer interface. 
    * Each observer registers with a concrete subject to receive updates.

## Implementing Observer Pattern
* The three key methods in the Subject interface are:
    * **subscribeObserver**, which is used to subscribe/register  observers so that if there is a change in the state of the subject, all these observers should get notified.
    * **unSubscribeObserver**, which is used to unsubscribe observers so that if there is a change in the state of the subject, this unsubscribed observer should not get notified.
    * **notifyObservers**, this method notifies the registered observers when there is a change in the state of the subject.

* The three key methods in the Observer interface are:
    * **update()** , method is called by the subject on the observer in order to notify it, when there is a change in the state of the subject.
    * **subscribe()** , method is used to subscribe itself with the subject.
    * **unsubscribe()** , method is used to unsubscribe itself with the subject.
* **ConcreteSubject** 
    * It implements the Subject interface and its key methods
    * It also stores the reference to the observers registered to it(observers is stored as list vs.).

* **ConcreateObserver** 
    * It implements the Subject interface and its key methods
    * On request, It can stores the reference to the subject it subscribed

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


