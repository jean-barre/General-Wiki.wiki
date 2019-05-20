# C++ 11

## Lambdas

A lambda expression is a mechanism for specifying a function object.
The primary use for a lambda is to specify a simple action to be performed by
some function. For example:  

```cpp
vector<int> v = {50, -10, 20, -30};

std::sort(v.begin(), v.end());  // the default sort
// now v should be { -30, -10, 20, 50 }

// sort by absolute value:
std::sort(v.begin(), v.end(), [](int a, int b) { return abs(a)<abs(b); });
// now v should be { -10, 20, -30, 50 }
```

To specify a lambda must be provided:

    - Its capture list: the list of variables it can use (in addition to its
        arguments) : [&] meaning "all local variables passed by reference"
                    [=] "passed by value" or default [].
    - (optionally) Its arguments and their types (e.g, (int a, int b))
    - The action to be performed (e.g., { return v[a].name<v[b].name; }).
    - (optionally) the return type using the new suffix return type syntax;
        but typically we just deduce the return type from the return statement.

