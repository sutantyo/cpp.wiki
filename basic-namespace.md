## Namespaces

#### Modules

An actual production code is very likely to consist of multiple parts, which in C++ land
are often referred to as *modules*.
In this context, a module usually means a single
[compilation unit](https://en.wikipedia.org/wiki/Single_Compilation_Unit) or
[translation unit,](https://en.wikipedia.org/wiki/Translation_unit_(programming))
consisting of a header and source files.
I should note that as far as I know there are no mentions of a module in C++ standards (yet);
the proposed addition of modules did not make C++11 nor C++14, but there are talks about including it
in C++17.
Stroustrup defined it as "a set of related procedures with the data they manipulate",
and his rule is
> _Decide which modules you want; partition the program so that data is hidden within modules_

and until the standards have a precise definition of what a module is,
let us use this more general description.

It is hard to see the value of namespaces when one has just started learning C++,
but if you consider that each module can contain hundreds of functions, classes, templates,
then using two modules can lead to name clashes. For example, both modules may have
a function called `print()`.

### Namespaces

A *namespace* allows you to group a set of declarations together under a common name.
For example
```cpp
namespace Name{
  void f1();
  void f2();
}

Name::f1(){ ... }
Name::f2(){ ... }
Name::f3(){ ... } // error: no declaration for f3() in
```
The implementation can and should be separated from the declaration, as shown above.
You cannot declare a new member of a namespace outside the namespace definition,
which is why `f3()` above leads to an error.
The syntax looks like the syntax for a [Class](basic-class), because classes are namespaces.
**A namespace is a scope**, thus `f1()` can be invoked inside `f3()`.

Namespaces can also be declare discontiguously, for example we can write
```cpp
namespace Name{
  void f1();
  void f2();
}
namespace Name{
  void f3();
}
```
and `f3()` will be added to the namespace. You can even declare the same item twice like so:
```cpp
namespace Name{
  void f1();
  void f2();
  void f3();
}
namespace Name{
  void f3();
}
```
which is useful when you want to expose the namespace to different parties. For example, you can
expose one namespace as the interface to the module users, and then to the implementers you can expose another namespace
that contains more items (e.g. helper functions). These two namespaces will coexist, and thus you have the benefit
of hiding unnecessary complexity from the users:
the namespace intended for the implementers can undergo much more changes without confusing the users. 

### Using Declaration and Directive

If `Name::f1()` is called multiple times, then it can be introduced into the scope with
the **using** declaration:
```cpp
using Name::f1;
```
and from then on, it can be invoked inside this scope by just using `f1()`. You can make ALL
names from a namespace available using the directive
```cpp
using namespace Name;
```
which is often seen in C++ tutorials, with the `using namespace std` directive.
It is generally not recommended to use this directive since you are reintroducing possibility
of a name clash.
