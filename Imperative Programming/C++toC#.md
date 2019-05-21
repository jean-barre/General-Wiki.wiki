This document helps moving from the C++ programming language to the C# one by
underlying the differences in the concepts and syntax.  
After this, it is recommended to take a tutorial and also adapt a previous C++
program to C#.

### 1. Simple inheritance:
In C++, classes and structs are virtually identical whereas in C#, they are
quite different. C# classes can implement any number of interfaces, but can
inherit from only one base class. Furthermore, C# structs do not support
inheritance, and do not support explicit default constructors (one is provided
by default).

### 2. Arrays are objects:
In C++ an array is merely a pointer. In C#, arrays are objects that include
methods and properties. For example, the size of an array can be queried via the
Length property. C# arrays also employ indexers that verify each index used to
access the array. The syntax for declaring C# arrays is different from that for
C++ arrays: the tokens "[]" appear following the array type in C#, not the
variable.

### 3. Bool as a type:
In C++, the bool type is essentially an integer. In C#, there is no conversion
between the bool type and other types.

### 4. Long type:
In C#, the long type is 64 bits, while in Microsoft C++, it is 32 bits.

### 5. Passing parameters:
In C++, all variables are passed by value unless explicitly passed with a
pointer or a reference. In C#, classes are passed by reference and structs are
passed by value unless explicitly passed by reference with the ref or out
parameter modifiers.

### 6. No switch statement in C#

### 7. Delegates:
C# delegates are roughly similar to function pointers in C++, are type-safe and
secure.

### 8. Base and override keywords:
C# supports the base keyword for calling the overridden base class members from
derived classes. Also, overriding virtual or abstract methods is explicit in
C#, using the override keyword.

### 9. Method hiding:
C++ supports the implicit "hiding" of method through inheritance. In C#, you
must use the new modifier to explicitly hide an inherited members.

### 10. General:
Preprocessor directives are used for conditional compilation. No header files
are used in C#.

### 11. Exception handling:
C# provides the finally keyword to provide for code that should be executed
regardless of whether an exception is thrown.

### 12. C# operators:
C# supports additional operators such as is and typeof. It also introduces
different functionality for some logical operators.  
is operator check if the object is non-null, and can be cast to the provided
type without causing an exception to be thrown (an instance of or a derived
one).  
typeof operator is used to obtain the System.Type object for a type.  
& computes either the bitwise AND if operands are integers or logical AND if
operands are bool.  
Same for the | operator and the OR bitwise and logical.
Same for the ^ operator and the exclusive-OR bitwise and logical.

### 13. typedef becomes using:
In C++, typedef is used to create shorter or more convenient names for types
that have already been declared. In C#, the using directive provides this
capability.

### 14. extern keyword:
In C++, extern is used to import types. In C#, extern is used to create aliases
for using different versions of the same assembly. This way some method defined
from an external library (C or C++) can be called.

### 15. static keyword:
In C++, static can be used both to declare class-level entities and to declare
types that are specific to a module. In C#, static is only used to declare
class-level entities.

### 16. main:
The Main method in C# is declared differently from the main function in C++.  
In C# it is capitalized, and always static. Also, support for processing of
command-line arguments is much more robust in C#.

### 17. Pointers
are allowed in C#, but only in unsafe mode.

### 18. Overloading
operators is performed differently in C#.

### 19. strings:
In C++ a string is simply an array of characters. In C#, strings are objects
that support robust searching methods.

### 20. The foreach keyword
enables you to iterate through arrays and collections.

### 21. Global scope:
In C#, global methods and variables are not supported. Methods and variables
must be contained within a class or struct.

### 22. #define preprocessing directive:
In C++ the #define directive is commonly used to declare constant values.  
In C# the #define directive cannot be used for this purpose. Constants in C#
are best defined as enumerated types (integral values only) or as static members
of a class or struct. If you have several such constants, consider creating a
separate "Constants" class to hold them.

### 23. Import statement:
In C++, types common to multiple modules are placed in header files.  
In C#, this information is available via metadata.

### 24. Local variables
cannot be used before they are initialized.

### 25. Memory management:
C++ is not a garbage collected language; memory that is not explicitly release
remains allocated until the process terminates. C# is a garbage collected
language.

### 26. Destructors:
C# has different syntax for deterministically releasing unmanaged resources.

### 27. Constructors:
Similar to C++, if you do not provide a class constructor in C#, a default
constructor is automatically generated for you. The default constructor
initializes all the fields to their default values.

### 28. C# does not support bit fields.

### 29. C# input/output services and formatting
rely on the run-time library of the .NET Framework.

### 30. In C#, method parameters cannot have default values.
Use method overloads if you want to achieve the same effect.

### 31. Generic types and methods
provide for type parameterization in a way that is similar to C++ templates.
There are significant differences, however.

### 32. static cast:
The as keyword is similar to a standard cast, except that rather than throw an
exception if the conversion fails, the return value is null. This is similar to
using static_cast in C++, which, unlike dynamic_cast, performs no run-time check
and hence does not throw an exception on failure.
