# DESIGN PATTERNS
Purpose:

    - Speed up the development process by providing tested, proven development
        paradigms.
    - Provide general solutions.
    - Allow developers to communicate using well-known, well understood names
        for software interactions.

## 1. CREATIONAL DESIGN PATTERNS
This pattern can be further divided into:

    - class-creation patterns: use inheritance effectively
    - object-creational patterns: use delegation

### A. ABSTRACT FACTORY DP
Provide an interface for creating families of related or dependent objects
without specifying their concrete classes.  

A hierarchy that encapsulates: many possible “platforms”, and the construction
of a suite of “products”.  

The Abstract Factory defines a Factory Method per product.  
Each Factory Method encapsulates the new operator and the concrete,
platform-specific, product classes.

### B. BUILDER DP
Separate the construction of a complex object from its representation so that
the same construction process can create different representations.  
Parse a complex representation, create one of several targets.

ex: Separate the algorithm for interpreting (i.e. reading and parsing) a stored
persistence mechanism (e.g. RTF files) from the algorithm for building and
representing one of many target products (e.g. ASCII, TeX, text widget).  
The focus/distinction is on creating complex aggregates.

### C. FACTORY METHOD DP
Define an interface for creating an object, but let subclasses decide which
class to instantiate. Factory Method lets a class defer instantiation to
subclasses.  
Defining a `virtual` constructor.

### D. OBJECT POOL DP
Object pools (otherwise known as resource pools) are used to manage the object
caching. A client with access to a Object pool can avoid creating a new Objects
by simply asking the pool for one that has already been instantiated instead.  
Generally the pool will be a growing pool, i.e. the pool itself will create new
objects if the pool is empty, or we can have a pool, which restricts the number
of objects created.
<div style="page-break-after: always;"></div>

### E. PROTOTYPE DP
Specify the kinds of objects to create using a prototypical instance, and create
new objects by copying this prototype.  
Co-opt one instance of a class for use as a breeder of all future instances.  
Declare an abstract base class that specifies a pure virtual “clone” method,
and, maintains a dictionary of all “cloneable” concrete derived classes. Any
class that needs a “polymorphic constructor” capability: derives itself from the
abstract base class, registers its prototypical instance, and implements the
clone() operation.

### F. SINGLETON DP
Ensure a class has only one instance, and provide a global point of access to
it.  
Encapsulated “just-in-time initialization” or "initialization on first use".  
The “static member function accessor” approach will not support subclassing of
the Singleton class.

## 2. STRUCTURAL DESIGN PATTERNS
**Structural class-creation patterns use inheritance to compose interfaces.  
Structural object-patterns define ways to compose objects to obtain new
functionality.**

### A. ADAPTER DP
Convert the interface of a class into another interface clients expect.  
Adapter lets classes work together that couldn’t otherwise because of
incompatible interfaces.  
Adapter is about creating an intermediary abstraction that translates, or maps,
the old component to the new system.

### B. BRIDGE DP
Decouple an abstraction from its implementation so that the two can vary
independently.  
Publish interface in an inheritance hierarchy, and bury implementation in its
own inheritance hierarchy.  
The interface class contains a pointer to the abstract implementation class.
This pointer is initialized with an instance of a concrete implementation class,
but all subsequent interaction from the interface class to the implementation
class is limited to the abstraction maintained in the implementation base class.

### C. COMPOSITE DP
Compose objects into tree structures to represent whole-part hierarchies.  
Composite lets clients treat individual objects and compositions of objects
uniformly.  
Recursive composition.  
Composites that contain Components, each of which could be a Composite.  
Directories that contain files, each of which could be a directory.

### D. DECORATOR DP
Attach additional responsibilities to an object dynamically.  
Decorators provide a flexible alternative to subclassing for extending
functionality.  
Client-specified embellishment of a core object by recursively wrapping it.

### E. FACADE DP
Provide a unified interface to a set of interfaces in a subsystem.  
Facade defines a higher-level interface that makes the subsystem easier to use.  
Wrap a complicated subsystem with a simpler interface.

### F. FLYWEIGHT DP
Use sharing to support large numbers of fine-grained objects efficiently.  
The Motif GUI strategy of replacing heavy-weight widgets with light-weight
gadgets.

Divided into two pieces: the state-dependent (extrinsic) part, and the
state-independent (intrinsic) part.  
Intrinsic state is stored (shared) in the Flyweight object.  
Extrinsic state is stored or computed by client objects, and passed to the
Flyweight when its operations are invoked.

Flyweights are stored in a Factory’s repository.  
The client restrains herself from creating Flyweights directly, and requests
them from the Factory.

### G. PRIVATE CLASS DATA DP

    - Control write access to class attributes.
    - Separate data from methods that use it.
    - Encapsulate class data initialization.
    - Providing new type of final - final after constructor.

It reduces the number of class attributes by encapsulating them in single Data
object.  
It allows the class designer to remove write privilege of attributes that are
intended to be set only during construction, even from methods of the target
class.

### H. PROXY DP
Provide a surrogate or placeholder for another object to control access to it.  
Use an extra level of indirection to support distributed, controlled, or
intelligent access.
Add a wrapper and delegation to protect the real component from undue
complexity.

## 3. BEHAVIORAL DESIGN PATTERNS
**About Class’s objects communication.  
Behavioral patterns are those patterns that are most specifically concerned with
communication between objects.**

### A. CHAIN OF RESPONSIBILITY DP
Avoid coupling the sender of a request to its receiver by giving more than one
object a chance to handle the request. Chain the receiving objects and pass the
request along the chain until an object handles it.  
Launch-and-leave requests with a single processing pipeline that contains many
possible handlers.  
An object-oriented linked list with recursive traversal.  
Clients “launch and leave” their requests at the entrance to the pipeline.

### B. COMMAND DP
Command decouples the object that invokes the operation from the one that knows
how to perform it.  
To achieve this separation, the designer creates an abstract base class that
maps a receiver (an object) with an action (a pointer to a member function).  
The base class contains an execute() method that simply calls the action on the
receiver.

### C. INTERPRETER DP
Given a language, define a representation for its grammar along with an
interpreter that uses the representation to interpret sentences in the language.  
Map a domain to a language, the language to a grammar, and the grammar to a
hierarchical object-oriented design.  

### D. ITERATOR DP
Provide a way to access the elements of an aggregate object sequentially without
exposing its underlying representation.  

The C++ and Java standard library abstraction that makes it possible to decouple
collection classes and algorithms.  

Promote to “full object status” the traversal of a collection.  
Polymorphic traversal.

### E. MEDIATOR DP
Define an object that encapsulates how a set of objects interact.  
Mediator promotes loose coupling by keeping objects from referring to each other
explicitly, and it lets you vary their interaction independently.

Design an intermediary to decouple many peers.  
Promote the many-to-many relationships between interacting peers to “full object status”.

### F. MEMENTO DP
Without violating encapsulation, capture and externalize an object’s internal
state so that the object can be returned to this state later.  
A magic cookie that encapsulates a “check point” capability.  
Promote undo or rollback to full object status.

### G. NULL OBJECT DP
The intent of a Null Object is to encapsulate the absence of an object by
providing a substitutable alternative that offers suitable default do nothing
behavior. In short, a design where “nothing will come of nothing”.

### H. OBSERVER DP
Define a one-to-many dependency between objects so that when one object changes
state, all its dependents are notified and updated automatically.  
Encapsulate the core (or common or engine) components in a Subject abstraction,
and the variable (or optional or user interface) components in an Observer
hierarchy.  
The “View” part of Model-View-Controller.

### I. STATE DP
Allow an object to alter its behavior when its internal state changes.  
The object will appear to change its class.  
An object-oriented state machine.  
wrapper + polymorphic wrappee + collaboration.

### J. STRATEGY DP
Define a family of algorithms, encapsulate each one, and make them
interchangeable.  
Strategy lets the algorithm vary independently from the clients that use it.  
Capture the abstraction in an interface, bury implementation details in derived
classes.  
A Strategy defines a set of algorithms that can be used interchangeably.

### K. TEMPLATE METHOD DP
Define the skeleton of an algorithm in an operation, deferring some steps to
client subclasses.  
Template Method lets subclasses redefine certain steps of an algorithm without
changing the algorithm’s structure.  
Base class declares algorithm 'placeholders’, and derived classes implement the
placeholders.

### L. VISITOR DP
Represent an operation to be performed on the elements of an object structure.  
Visitor lets you define a new operation without changing the classes of the
elements on which it operates.

The classic technique for recovering lost type information.  
Do the right thing based on the type of two objects.  
Double dispatch.
