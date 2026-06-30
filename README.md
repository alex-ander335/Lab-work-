Constructor (\_\_init\_\_): Automatically runs during object creation to initialize attributes and prepare the object for immediate use.

&#x20;

&#x20;Informal String Representation (\_\_str\_\_): Provides a human-readable, user-friendly string layout displayed when an object is printed.

&#x20;

&#x20;Formal String Representation (\_\_repr\_\_): Provides an official, developer-oriented representation primarily used for debugging and logging.

&#x20; 

Length Method (\_\_len\_\_) : Defines what an object's length means, allowing custom objects to work naturally with the built-in len() function.



&#x20; Equality Comparison (\_\_eq\_\_): Defines how objects are compared using the == operator based on content rather than memory location. 



&#x20;Operator Overloading (\_\_add\_\_, \_\_sub\_\_, \_\_mul\_\_): Defines how mathematical operators (like +, -, and \*) behave when applied to custom objects.



&#x20; Item Access (\_\_getitem\_\_): Enables an object to behave like a sequence or container by allowing elements to be accessed via indexing notation (obj\[index]).



&#x20; Item Assignment (\_\_setitem\_\_): Enables values to be stored or modified using indexing notation (obj\[index] = value). 

&#x20;Membership Testing (\_\_contains\_\_): Determines how the in operator behaves when querying if an item exists within the object. 



&#x20;Callable Objects (\_\_call\_\_): Allows an instance of an object to be invoked or called exactly like a function while maintaining internal state.



&#x20; Iteration Support (\_\_iter\_\_):  Together they form the foundation of Python's iterator protocol, enabling custom objects to work inside for loops.



&#x20; Boolean Evaluation (\_\_bool\_\_): Controls truth-value testing and determines how an object behaves in Boolean contexts (such as if object:). 



&#x20;Destructor Method (\_\_del\_\_): Executed when an object is about to be destroyed or removed from memory (though context managers are generally preferred for critical resource cleanup).  

