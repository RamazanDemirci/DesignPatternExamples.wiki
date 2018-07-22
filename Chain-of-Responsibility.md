## What is the Chain of Responsibility Pattern

* The Chain of Responsibility Pattern is a kind of behavior pattern
* It focus on the relationship among the objects.
* It concern about the delegation of responsibility among them and simplifies their intercommunication
* It helps to organise the control flow of object behaviour dynamically

* Each command handler contains the reference of the next object in the chain, basically it creates a linklist of handlers.
* Each node(command handler) of this linkedlist perform the request acordingly and pass to next node, so that the request is performed by specific path that built by objects 
* So, this pattern is all about providing a mechanism to allow a number of objects to attempt to handle a request, independently of any other object in the chain.


**references :**

    https://www.codeproject.com/Articles/870624/Chain-of-Responsibility-ReExplained