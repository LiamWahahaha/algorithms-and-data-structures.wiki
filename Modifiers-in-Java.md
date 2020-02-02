# What are modifiers?
  * Modifiers are prefixes that can be applied in various combinations to the methods and variables within a class and, some, to the class itself.
  * A recommended order:
    * <access> static abstract synchronized <unusal> final native
      * where <access> can be _public_, _protected_, or _private_
      * <unusal> includes _volatile_, and _transient_
        * To Be Continued
# Method and Variable Access Control
  * The Four P's of Protection (public, package, protected, and private)
    * Public - Declare the method or variable to have _public_ access so that it can be visible to all the classes outside its class
    * Package - Source files are replaced by the notion of packages, which can group classes
    * Protected - The third relationship is between a class and its present and future subclasses. These subclasses are much closer to a parent class than to any other _outside_ classes for the following reasons:
      * Subclasses are usually more intimately aware of the internals of a parent class
      * Subclasses are often written by you or by someone to whom you've given your source code
      * Subclasses frequently need to modify or enhance the representation of the data within a parent class
    * Private - The final relationship comes full circle, back to the distinction between the inside and outside of the class
# The Conventions for Instance Variable Access
  * A good rule of thumb is that unless an instance variable is constant, it should almost certainly be private.
## Accessor Methods
  * Check Day 15 - AccessorMethod.java 
