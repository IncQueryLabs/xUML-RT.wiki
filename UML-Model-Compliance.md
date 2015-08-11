This page contains the UML modeling elements supported in the xUML-RT language and the support level from Model Executor, Model Compiler point of view. 

**Note:** The elements not listed in the table below will not be supported by xUML-RT

FS: Fully Supported

PS: Partly Supported

NS: Not Supported

| UML Model Element                         |  MC  | MC Comment            |  ME  |      ME Comment       |
|-------------------------------------------|------|-----------------------|------|-----------------------|
| **Model**                                 |      |                       |      |                       |
| Package in Model                          | FS   |                       |  FS  |                       |
| Capsule in Model                          |      |                       |  NS  |                       |
| Component in Model                        | FS   |                       |  NS  |                       |
|                                           |      |                       |      |                       |
| **Package**                               |      |                       |      |                       |
| Class in Package                          |  PS  | Classes in packages inside components are supported |  FS  |                       |
| Data Type in Package                 |  NS    |                       | NS     |                       | 
| SignalEvent in Package               |      | Class Event or Protocol Signal, please clarify this part -> A: Both can be defined in a package |      |                       | 
|                                      |      |                       |      |                       |
| **Component**                        |      |                       |      |                       |
| Package in Compon ent                 | FS   |                       | FS   |                       | 
| Class in Component as NestedClassifier| FS   |                       | PS   |                       | 
| Class in Component as PackagedElement|      |                       |      |                       | 
|                                      |      |                       |      |                       |
| **Class**                            |      |                       |      |                       | 
| Class: Name                          |  FS  |                       |  FS  |                       | 
| Class: isAbstract                    |  NS  |Is this feature is required? -> A: yes please support this|  NS  |                       | 
| Class: isActive                      | NS   |                       | NS   |                       | 
| Class: Visibility (Private, Public)|   NS   |                       | FS   |                       |
| Class Property                     |   FS   |                       | FS   |                       |
| Class Property: Name               |   FS   |                       | FS   |                       |
| Class Property: Type<BR>* UML Primitive Types<BR>* Enumeration<BR>* Structured Type<BR>* Named Primitive Types<BR>* Constrained Types     |   PS   |                       | PS   |                       |
| Class Property: isDerived         |  NS    |                       | NS   |                       |
| Class Property: isUnique          |  FS    |                       | FS   |                       |
| Class Property: isOrdered         |  FS    |                       | FS   |                       |
| Class Property: Visibility<BR>(Public, Private, Protected)       |  FS    |                       |  |                       |
| Class Property: Multiplicity<BR> (1,0..1,0..\*,1..\*)      |  FS    |                       | FS     |                       |
| Class Property: Default Value     |   NS   | How to define this for complex types? | NS     |                       |
| Class: Operation                   |  FS    |                       | FS   |                       |
| Class Operation: Name              |  FS    |                       | FS   |                       |
| Class Operation: isStatic          |  FS    |                       | NS   |                       |
| Class Operation: Constructor (name: Class name)| FS   | Based on name  | NS   |                       |
| Class Operation: Destructor (name: destroy) |  FS   | based on name -> A: the method name should be destroy and should have the destroy stereotype    | NS   |                       |
| Class Operation Parameter          |  FS    |                       | FS   |                       |
| Class Operation Parameter: Name    | FS     |                       | FS   |                       |
| Class Operation Parameter: Type<BR>* UML Primitive Types<BR>* Enumeration<BR>* Class<BR>* Structured Type<BR>* Named Primitive Types<BR>* Constrained Types<BR>* Class  | PS     |                       | PS     |                       |
| Class Operation Parameter: isUnique  |  FS    |                       | FS     |                       |
| Class Operation Parameter: isOrdered  |   FS   |                       | FS     |                       |
| Class Operation Parameter: Direction<BR>(in, out, inout, return)       |  ?    | Specify behaviour | FS |                       |
| Class Operation Parameter: Multiplicity<BR> (1,0..1,0..\*,1..\*)| FS     |                      | FS     |                       |
| Class: Reception                   |  FS    |                       | FS     |                       |
| Class Reception: Name              |      | Not used -> please specify how to use this information  | FS     |                       |
| Class Reception: Signal            | FS     |                       | FS     |                       |
| Class: Signal               |   FS   |                       | FS     |                       |
| Class: Port                 |   NS   |                       | NS     |                       |
| Class: State Machine as OwnedBehavior (marked as Classifier Behavior)  |  FS    |                       | FS     |                       |
| Class: Generalization (single, multiple) |  NS    |                       | FS     |                       |
|                                      |      |                       |      |                       |
| **Signal**                         |      |                       |      |                       |
| Signal Property                     |  FS    |                       | ?     |                       |
| Signal Property: Name               |  FS    |                       |      |                       |
| Signal Property: Type<BR>* UML Primitive Types<BR>* Enumeration<BR>* Structured Type<BR>* Named Primitive Types<BR>* Constrained Types     |  PS    |                       | PS     |                       |
| Signal Property: isUnique          |   FS   |                       |      |                       |
| Signal Property: isOrdered         |   FS   |                       |      |                       |
| Signal Property: Multiplicity<BR> (1,0..1,0..\*,1..\*)      |   FS   |                       |      |                       |
| Signal Property: Visibility (Public)|  FS    |                       |      |                       |
| Signal Single Generalization       |   FS   |                       | NS     |                       |
|                                      |      |                       |      |                       |
| **State Machine**                    |      |                       |      |                       |
| Initial PseudoState                  |   FS   |                       | FS     |                       |
| Terminate PseudoState (only in a Class)|  FS    |                      | FS     |                       |
| Transition                           |      |                       |      |                       |
| Transition: Name                     |  FS    |                       | FS     |                       |
| Transition: Kind<BR>(External, Internal)   |   ?   | As internal trigger?                       | ?     |                       |
| Transition: Effect (rALF OpaqueBehavior)| PS     | Not yet integrated with rALF generator | PS     |                       |
| Transition: single/multiple Trigger      |  PS    | Currently only single is supported ( We have an explicit validation rule NOT to allow multiple triggers ) | ?     |                       |
| Transition: SignalEvent as Trigger|  FS    |                       | FS     |                       |
| Transition: Guard Constraint (rALF OpaqueExpression)|  PS    |  Not yet integrated with rALF generator  | NS |                     |
| State                           |   FS   |                       | FS     |                       |
| State: Name                     |   FS   |                       | FS     |                       |
| State: Entry (rALF OpaqueBehavior)|   PS   | Not yet integrated with rALF generator  | FS     |                       |
| State: Exit (rALF OpaqueBehavior)|  PS    |  Not yet integrated with rALF generator  | FS     |                       |
| State Machine redefinition           |      |                       | NS     |                       |
|                                      |      |                       |      |                       |
| **Association**                      |      |                       |      |                       |
| Association: Name                    |   FS   |                       | FS     |                       |
| Association Member End: Name         |   FS   |                       | FS     |                       |
| Association Member End: Owner (Association)|  ?    | What to do with this information? -> A: this is the only way how associations ends can be owned| FS     |                       |
| Association Member End: Navigability  |  PS    | Currently only bidirectional is supported | PS     |                       |
| Association Member End: Multiplicity<BR>(1,0..1,0..\*,1..\*)|  FS    |                       |      
| Association Member End: isOrdered|  FS    |                       | FS     |                       |
| Association Member End: isUnique    | FS     |                       | FS     |                       |
|                                      |      |                       |      |                       |
| **Association Class**                |  NS    |                       | FS     |                       |
| Elements from Class                  |      |                       | FS     |                       |
| Elements from Association            |      |                       | FS     |                       |
|                                      |      |                       |      |                       |
| **Data Type**                        |      |                       |      |                       |
| UML Primitive Types (Boolean, Integer, String, Real)|  FS    |                       | FS     |                       |
| Enumeration                          |  NS    |                       | NS     |                       |
| Named Primitive Types (Data Type generalizing a primitive type)|  NS    |                       | NS     |                       |
| Constrained Types                    |  NS    |                       | NS     |                       |
|                                      |      |                       |      |                       |
| **Structured Data Type** |   NS   |                       | NS      |                       |
| Structured Type: Name |      |                       |      |                       |
| Structured Type Property |      |                       |      |                       |
| Structured Type Property: Type<BR>* UML Primitive Types<BR>* Enumeration<BR>* Structured Type<BR>* Named Primitive Types<BR>* Constrained Types     |      |                       |      |                       |
| Structured Type Property: isUnique          |      |                       |      |                       |
| Structured Type Property: isOrdered         |      |                       |      |                       |
| Structured Type Property: Visibility (Public)|      |                       |      |                       |
| Structured Type Property: Multiplicity<BR> (1,0..1,0..\*,1..\*)      |      |                       |      |                       |
| Structured Type Single generalization |      |                       |      |                       |
|                                      |      |                       |      |                       |
| **Port**                             |  NS    |                       | NS     |                       |
|                                      |      |                       |      |                       |