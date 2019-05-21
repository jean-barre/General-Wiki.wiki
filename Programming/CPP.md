# CPP Notes

## Chapter 0: Makefile
Global syntax is:   

    target: dependencies
        command-line-using-dependencies-to-create-target

make looks for the `all` target.  
most of the times, the `clean` target removes .o files and `distclean` removes
the executables.

### Variables
Variables are declared using VAR = value.  
Variables are accessed using $(VAR).

root-config is a Makefile tool for getting the flags for compilation, linking
and libraries.

### Functions
Some functions can be used for variable definition.  
`$(shell [command])` and `$(subst old_str, new_str, target)` are the main one.

ex:
```shell
    CPPFLAGS = -g $(shell root-config --cflags)
    SRCS = tool.cpp support.cpp
    OBJS = $(substr, .cpp, .o, $(SRCS))
```

### Rules

    - `%` refers to a pattern
    - `$<` refers to the first dependency
    - some implicit variables:
        - CC: compilateur C
        - CXX: compilateur C++
        - LD: linker
        - CFLAGS, CXXFLAGS et LDFLAGS: compilation flags
        - CPPFLAGS: pre-precossor flags
        - LDLIBS: library to be linked

ex:
```shell
    %.o: %.c
        $(CC) $(CFLAGS) -c $<
```

## Chapter 1: Introduction

headers and macro are managed by the pre-processor.
The object module declare variables and functions at assembler level.

Static libraries gather modules (ex: `<stdio.h>`, `<stdlib.h>`, `<string.h>`,
maths, lexical analysis etc...).

Dynamic libraries share code/variables between processus managed by the OS.
This code is available during runtime only, this is why pointer of function are
used.

Variables scope can be global, namespace, class, function or loop.

Types are:

    1. char: 1 octet
    2. int: 4 octets. Value range is [-2^32 - 1; 2^31 - 1]
    3. long: 4 octets.
    4. __int64: 8 octets.
    5. float: 4 octets. 7 significant digits.
    6. double: 8 octets, 11 significant digits.
    7. long double: 10 octets, 15 significant digits.

Play with bites using `&`, `^`, `|`, `>>` and `<<`.  
The result of a shift operation is undefined if the right operand is negative,
or greater than or equal to the length in bits of the promoted left operand.

Some functions can have an undefined number of argument: int somme(int n, ...)

### Pointers and references

```cpp
char x = 'e';
char *p;
p = &x;

std::cout << *p << std::endl; // prints 'e'
std::cout << &x << std::endl; // prints 0x002

char *pt = "SALUT";
std::cout << pt[1] << std::endl; // prints 'A'
std::cout << *(pt+1) << std::endl; // prints 'A'
pt++;
std::cout << *p << std::endl; // prints 'A'
```

Memory de/allocation can be done using malloc() and free() and transtyping the
allocated space. Those functions are good for code portability but you may
prefer new and delete. This kind of dynamic memory allocation affects the heap.
Recursive functions is DMA again but affects the stack, just like static memory
allocation.

Function pointers usage:
```cpp
typedef int(*pf_compare)(void*, int, int)
int int_compare (void* T, int p1, int p2) {}

void fcn(pf_compare pfc) {}

// So we can call
fcn (&int_compare)
```

Reference variables allow you to create a second name for the a variable that
you can use to read or modify the original data stored in that variable. Just 
like pointers, it enables side effects. It is prefered to pointers for safety
matters.
```cpp
char c = 'e';
char $refc = c
```

Typedef on references are used for long anotations.

```cpp
enum Jour {lundi (=0), mardi, ...} // matches to an int
```

Interrupts are used for OS and drivers programming.
Flags are returned values in case of error.
ex:
```c
#include <errno.h>

f = fopen("file.txt", "rb")
if (f == NULL) {
    printf("Erreur #%d\n", errno);
    printf("Erreur: ");
    printf("msg = %s\n", sterror(errno));
}
```

Exceptions are linked to the running environment and safer.
```c
void func() {
    try {
        func2()
    } catch(ExceptionClass) {
        printf("error!");
    }
}

void func2() {
    if (error) {
        throw ExceptionClass();
    }
}
```

## Chapter 2: C to C++

Union is like a structure where fields use the same memory space:
>the union's size is the size of the biggest field.
```c
enum TNM { t_null, t_int, t_float, t_double };
struct Nombre {
    char t_nb;
    union Valeur {int nb_i; float nb_f; double nb_d } val;
};
```
Evoid multiple inclusion using:
    - #ifndef TOTO #define TOTO ... #endif
    - #pragma once

The `memcpy(st_destination, st_source, sizeof(Nombre))` produce a copy of a source
structure to a destination one. It is not a reference.

There are three way to give parameters to a function:

    - by value: fcn(struc), copy the structure in the stack, prevents side
        effects
    - by reference: fcn (struct &), enable side effects but not possible in C.
    - by pointer/address: fcn(struct *), enable side effects, enable pointers'
        arithmetic.

Memory is managed by blocs of 4Ko by paging logical addresses. The microproc is
responsible of translation between physical and logical addresses.

The memory of a program is usually divided this way:
    - the heap: global variables, new, malloc
    - the stack: local variables, recursive func stacking
    - the code: functions, instructions
    - the processus descriptor: processus id, state, resources

Representation of a structure in a 32bits microproc:
```c
struct Personne {
    char age;
    char*nom;
}
```
| age |   |   |   | name[0] | name[1] | name[2] |   |
|-----|---|---|---|---------|---------|---------|---|

## Chapter 3: Object Oriented Programming

Fields and methods are **private** by default, or **protected**, **public** and
**friend**.
An **interface** is a class which can't be instanciated.

The syntax `::` refers to a namespace.
The object `this` of type `Classe*` makes the difference between a field and a
local variable. Can be useful for accessing the object's address. Cannot access
to private field of a parent class.

The object is destroyed when exiting the scope or calling delete.

Always evoid the copy of an object by assignment. Evenmore when the class ownes
pointer fields. Except if it ownes a copy constructor and a copy assignment
operator:

    - Chain::Chain (const Chain &ch)
    - Chain& Chain::operator= (const Chain &ch)

The constructor of a derived class calls as soon as possible the constructor of
the base class.  
    ex: `Derived::Derived (args): Base1 (args), Base2 (args) {}`

Java and C# programers cannot do multiple heritance since they use only one
keyword to refer the base class (super or base), while C++ uses Base::

In the diamond problem case, classes B and C are derived from A and class D is
derived from D and C. The operator `::` permit to specify which member access.
The keyword `using` can do the job too.
If need to be kept an only inheritance of A from D, B and C class must have a
virtual inheritance: `class B: public virtual A {};`

Inheritance publicity and accessibility in the derived class.

    1. if inheritance is public then:
        - a public member of base is public
        - a protected member of base is protected
        - a private member of base is unreachable
    2. if inheritance is private then whatever the publicity of the member in
        the base class, it becomes private in the derived class.
    3. if inheritance is protected then:
        - a public member of base is private
        - a protected or private member of base is protected

The derived constructor must call the base constructor before any other
instruction:  
    `Derived::Derived (arg1, arg2): Base (arg1)`.

Dynamic allocation: for building an array of a defined class Chain, every item
of the array must be initialized using its constructor:
```cpp
Chain **chains = new Chain*[10];
for (int i=0; i<10; i++)
    chains[i] = new Chain(75);
```

Polymorphism require casting.

C++ is a compiled language, meaning it is highly typed.

The keyword virtual delay the link edition btwn the variable and its type.
It is not necessary in the definition of the overloaded method.
It also works with references.
>NB: it makes runtime longer.

A pure virtual method means it has no implementation.  
    ex: `virtual void deplacer() = 0;`
An abstract class is a class which has at least one pure virtual method. It is
not instantiable.  
An interface is an abstract class made of pure virtual method only.

The static fields are not counted when calling sizeof.
The static fields are shared between templates of the same type.
Typed parameters of a template must be const.  
    ex : `template <int i> or template <typename T>`

Friends function can access to private members of a class:
```cpp
class Chain {
...
friend void print(Chain&);
};
```

### Templates
Template functions are defined this way:
```cpp
template<class T> T func (T a, int b) {...}
// can be specialized to a specific type for optimization purpose:
template<double> double func (double a, int b) {...}
```

Template classes are defined this way:
```cpp
// with float as default type
template<class T=float> class Matrix {...}
// declared with:
Matrix<double> m();
```
in order to print values of type T, the operator `<<` of ostream can be used
since it is overloaded for any C++ primitive type.

## Chapter 4: SL: Standard Library

Any C++ version/compiler is delivered with a set of standard features: the SL.
The syntax `using namespace hello` creates an alias for each member of hello.
The SL offers the following features:

    - the C SL
    - standard I/O streams:
        - integrated streams: cout and cerr instances of class ostream,
            cin instance of class istream
        - file streams: classes ofstream and ifstream derived of ostream and
            istream

    - the STL: Standard Template Library offering the features:
        - vectors
        - strings and string streams: classes ostringstream and istringstream
            defined by sstream
        - algorithms
        - data structures
        - numerical computing

### C SL Heritage
math.h becomes **cmath.h**
**cctype** is useful to get information from or update a char/string.  
**ctime** offers the `time()` function (# of seconds since 01/01/1970) useful to
know computing time and generate random numbers.  
**cstdlib** provides `rand()` and `srand()`. The latter one initialize the sequence
of random figures of the first one. To be used with `time()` to be random.  

### The STL
The locale class define several facets dedicated to formatting by STL streams.

The string class is designed to be compatible with `char*`, improve performance
and managed different character encoding format than ASCII.
The length of the char chain becomes variable.
```cpp
//constructors
string s1; //empty chain
string s2 = "";
string s3 = "Bonjour";
string s4(s3);
string s5(s3.begin(), s3.end());
string s6(s3, 0, s3.length());

//iterator
string::iterator p=find(s3.begin(), s3.end(), 'n');
if (p==s.end)
    cout << "No 'n' char in this string" << endl;
else
    cout << "'n' char found at position: " << *p << endl;
```
The following operator have been overloaded:

    - the index operator []
    - the assignment operator =
    - the insertion operator +=
    - the concatenation operator +
    - the comparison operators ==, !=, <, >=

Method `insert(int pos, char*)`  
Method `compare(str2)` similar to `strcmp()`  
Methods to convert to `char*`:

    - data() copy the data in an allocated space and return the pointer.
    - c_str() do the same and add 0 at the end to match C implementation.
    - copy(buffer, length) to copy the content in the buffer (to be freed).
See also `find()`, `replace()` and `substr()`.

Dynamic containers are often based on the vector. Here is a basic usage:
```cpp
vector<string> tab;
vector<string>::iterator iter;

tab.insert(tab.begin(), "Mozart");
tab.insert(tab.begin(), "Beethoven");

for (iter=tab.begin; iter!= tab.end(); iter++)
    cout << (*iter) << " ";
```
The available containers are:

    Sequences:
    - vectors.
    - lists: optimized for insertion and deletion.
    - deques: optimized for insertion and deletion at extremities.
    Sequences adaptators made from sequences:
    - stacks (LIFO): with methods top(), push() and pop().
    - queues (FIFO): with methods front(), back(), push() and pop().
    - priority queues: good for shortest path algorithm.
    Associative containers:
    - map: a sequence of key/value.
    - multimap: a map where key duplication is allowed.
    - set: a map dealing with key only, values may have no relation.
    - multiset: a set where key duplication is allowed.

Some methods are common to those containers:

    - size()
    - empty()
    - clear()
    - a.swap(b) to exchange the content of the two containers.

Also common to containers are iterators and its function to `insert()` after it
or `erase()` it, and functors.
There are actually 5 kinds of iterators. Only two kinds are used by iterators:

    - bidirectional iterators: allow to move forth and back one-by-one using
        the operators ++ and --. Used by map, set and list.
    - random access iterators: allow to move at any position in the container
        using ++, --, + 5, - 3. Used by vector and deque.

In a map, an interator points at a pair, with properties first for the key and
second for the value.

A fonctor is a class featuring a () operator:

```cpp
class Remplir {
    public:
        Remplir (int i) : m_valeur(i)
        {}

        int operator()()
        {
            ++m_valeur;
            return m_valeur;
        }

    private:
        int m_valeur;
};

int main()
{
    vector<int> tab(100,0); //Un tableau de 100 cases valant toutes 0

    Remplir f(0);

    for(vector<int>::iterator it=tab.begin(); it!=tab.end(); ++it)
    {
        *it = f(); //On appelle simplement le foncteur sur chacun des éléments du tableau
    }

    return 0;
}
```

The `<functor>` header provides pre-defined functors.
Predicates are functors with only one arguments and returning a boolean.

By default, the map sorts its key using the `<` operator. But this can be
overriden in the map constructor.

### STL Algorithms

`void generate (std::iterator, std::iterator, functor)` apply the functor for every
element of the container between the two iterators.  
`int count (std::iterator, std::iterator, value)` returns the number of elements
between the iterators equal to value.  
`int count_if (std::iterator, std::iterator, predicate)` apply the predicate (test)
between the two iterators.  
`std::iterator find (std::iterator, std::iterator, value)` returns an iterator
where an element equals value or container.end() if not found.  
`std::iterator find_if (std::iterator, std::iterator, predicate)` is similar.  
Also exists the min_element() and max_element() functions.  

`void sort (std::iterator, std::iterator)` can only be applied to containers
with random access iterators: vectors and deque.  
`void sort (std::iterator, std::iterator, functor)` uses a comparison functor
 (different from classic `<`) to sort the container.  
`void for_each (std::iterator, std::iterator, functor)` enable to review every
elements between the iterators in order to compute a value or print them.  
`void transform (std::iterator cont1.begin(), std::iterator cont1.end(),
    std::iterator cont2.begin(), std::iterator cont3.begin(), functor)` enable to
apply the functor using cont1 and cont2 as argument and store the result in cont3.  
_Make sure cont2 and cont3 are at least as large as cont1._

### Stream iterators

There are also iterators dedicated to input streams (cin and ifstream) and
output streams (cout, cerr and ofstream). Like any iterator, it is declared in
the header `<iterator>`.  
Using those iterators can be done this way:
```cpp
#include <iostream>
#include <iterator>
using namespace std;

int main() {
    // output
    ostream_iterator<double> it(cout, ", ");
    *it = 3.14;
    *it = 2.71;
    // input
    ifstream fichier("data.txt");
    istream_iterator<double> it2(fichier); //Un itérateur sur le fichier
    istream_iterator<double> end;         //Le signal de fin

    while(it2 != end)   //Tant qu'on a pas atteint la fin
    {
        cout << *it2 << endl;  //On lit
        ++it;                 //Et on avance
    }
    return 0;
}
```
Those iterators can be useful for the following algorithms:
`copy (std::iterator src.begin(), std::iterator src.end(), 
std::iterator dest.begin())` with a destination container large enough to store
the data.  
The back_insert_iterator can be useful to increase the storage size.  
The previous `count()`, `min_element()` and `max_element()` algorithms can be
used too.  

The header `<sstream>` features istringstream and ostringstream and the str()
function to get the string.

### Other usage of the SL

Strings can be used as vector containers: get iterators and apply functors.  

It is possible to use any algorithm of the SL on static tables. Since those
tables are not objects, it is not possible to retrieve an iterator, but it can
be done using pointers:  
```cpp
#include <algorithm>
using namespace std;

int main()
{
    int const taille(1000);
    double tableau[taille];     //On déclare un tableau

    //Remplissage du tableau…

    double* debut(tableau);     //Les deux itérateurs
    double* fin(tableau+taille);

    sort(debut, fin);           //Et on trie

    return 0;
}
```

The `<complex>` header provides useful features to manipulate complex numbers
such as norm and conjugate.  

A `valarray` is a table with a defined size. It is useful to apply operations
over a whole array.

## Extra notes

### external vs internal linkage
When writing an implementation file, the compiler generates a translation unit.
This is the object file from your implementation file plus all the headers
`#include` into it.

Internal linkage refers to everything only in scope of a translation unit.

External linkage refers to things that exist beyond a particular translation
unit. In other words, accessible through the whole program, which is the
combination of all translation units (or object files).
```cpp
int i; // extern by default
const int ci; // static by default
extern const int eci; // explicitly extern
static int si; // explicitly static

// the same goes for functions (but there are no const functions)
int foo(); // extern by default
static int bar(); // explicitly static
```

### lvalue and rvalue
lvalue is anything whose address is accessible. It means we can take address of
lvalue using & operator. An rvalue is the opposite.
```cpp
int x = 1;
int *pt = &x; // is OK --> x is an lvalue
int *pt1 = &(x+1) // compile error --> (x+1) is an rvalue
```

A function is always an rvalue except if it returns a reference.

### Casting
class convertion can be done writing a specific copy constructor, assignment
operator or a type-cast operator:
```cpp
class B {
    public:
    // conversion from A (explicit constructor):
    B (const A& x) {}
    // conversion from A (assignment operator):
    B& operator= (const A& x) {return *this;}
    // conversion to A (type-cast operator)
    operator A() {return A();}
};
```

The keyword explicit prevents the compiler to do implicit conversion:
```cpp
class Foo {
public:
    int m_foo;
    // single parameter constructor, can be used as an implicit conversion
    explicit Foo (int foo) : m_foo (foo) {}
};

void DoBar (Foo foo) {
    int i = foo.m_foo ();
}
int main () {
    DoBar(42); // is prevented by the explicit keyword
}
```

Conversion operators also exists:

    - const_cast<type> expr, allow conversion from a pointer of class to the
        same class, but it temporarily removes the const keyword.
    - reinterpret_cast<type> expr ensure the conversion between two different
        types. Can be useful when interfacing with an opaque API.
    Specific concersion operators for base-to-derived or the opposite.
    - static_cast<type> expr makes sure an implicit conversion exists. Is
        generally useful when converting enumeration to int. Executed at compile
        time.
    - dynamic_cast<type> expr is executed at runtime. If the conversion cannot
        be done, it returns NULL. The base-to-derived conversion requires both
        types to be polymorphic, means have at least one virtual method (the
        destructor is useful).

deleting a pointer to a base class which points to a derived object is legal
assuming the base destructor is virtual.  
deleting an array of objects using a base class pointer is undefined.
