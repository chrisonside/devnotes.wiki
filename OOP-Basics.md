#OOP Basics

<http://www.jamesbooth.com/OOPBasics.htm>


Object Orientation is more than just Classes and Objects - it is a whole thought process about building applications. 
 
OO = an approach to software development in which we focus on objects and their attributes and responsibilities. 

Think of any business problem and it will involve objects - customers, invoices etc. And in any busines problem, these objects will have attributes (e.g. name, weight) and responsibilites (e.g. pay an invoice, fulfill an order). 

An OO approach starts with analysis of the business problem - identifying objcts involved and what their attributes and responsibilities are. OO closely parallels the real world. 

**OO can be defined as**: 

* a system of components which encapsulate data and function
* which inherit data and function from other components
* and communicate via messages with each other. 

##Classes

In classical OO languages, we not only identify the objects involved, but organise them into classes (of objects).

Edward Yourdan - a class is a collection of one or more objects with a uniform set of attributes and services, including a description of how to create new objects in the class. 

In classical OO languages (like PHP, not JavaScript), the terms instance and object are interchangeable. 

####Difference between a Class & an Object

An object has state, behaviour and identity. The structure and behaviour of similar objects are defined in their common class. 

So a Class is the blueprint, or definition for an object. A Class doesn't ever really exist, it is simply plans. We use the Class to create an Object (i.e. something which actually exists, has an identity, has values in its properties and which can execute behaviours).

Think of building a house. The house is the actual object, but the plans (that the architect draws up) are a class. You can't move in and live in the plans! The house is the actual object. but you need to use the plans to build a house. 

##Concepts of OO
#####Abstraction
The ability to create a high level class definition that has little or no detail included in it. So we can abstract something to a simple class definition and only add detail later in the process. 

#####Specialisation
We see this concept in **class structures** - its the ability to make lower level subclasses more detailed than their parent classes. 

Technically it's defined as the aiblity on an object to inherit operations and attributes from a parent class (with possible restrictions and additions)

Abstraction and specialisation work in conjunction with each other.  Abstraction allows us to define high level classes that lack minute details of implementation while specialization supports the introduction of those details later in the class design.



Encapsulating functionality into discrete blocks of code results in better maintainability.
 