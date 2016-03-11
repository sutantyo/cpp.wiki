## Exceptions

[Click here to read C++ FAQ entry on exceptions.](https://isocpp.org/wiki/faq/exceptions#why-exceptions)

### Why exceptions?

I am sure that it goes without saying that you will need to do some error handlings in your code.
So how exactly do you go about doing this?
If you wrote a function that computes some return value and it
detected that there is a mistake with the input (e.g. exceeding
a max value), what should it do?

In a tightly-coupled code, you can try to catch an error and then
deal with it accordingly. However, when you are writing a module,
you may not have control on how to handle the error after a call is
made. The only method to communicate the error
to the caller is by using some sort of return value,
i.e. *error reporting*.

### Simple example

In C++, error reporting is done by the use of *exceptions*.
For example, without using any advanced constructs, we can write:

```cpp
// simple_example.cpp
#include<limits>
#include<iostream>

struct Range_error{
  int i ;
  Range_error(int ii) {i = ii;}
};

char to_char(int i){
  if (i < std::numeric_limits<char>::min() || std::numeric_limits<char>::max() <i)
    throw Range_error(i);
  return i;
}

int main(){
  std::cout << to_char(90) << std::endl;
  std::cout << to_char(10000) << std::endl;
}
```
Without the if statement inside ``to_char``, the code will compile and run successfully,
albeit producing some gibberish output.
The if condition would cause the program to exit with uncaught exception of type Range_error.
Notice that ``to_char`` throws an object instead of returning it.

A thrown object can be caught if wrapped in a try-catch block:
```cpp
try {
  char c = to_char(i);
}  
catch (Range_error){
  std::cerr << "Caught an error" << std::endl;
}
```
The catch block is what we call an *exception handler*.
The name of the object being thrown is optional, but when given a name, you can use it
to access the object properties, e.g
```cpp
catch (Range_error x){
  std::cerr << "caught error value " << x.i << std::endl;
}
```

### Key points

* If an exception is thrown and no try-block catches it, the program terminates.
  It does not matter if the try-block catches other kind of thrown exceptions,
  as soon as one is not caught, the program terminates.
* Exception handlers can be nested.
* Exceptions are always thrown to the caller of the try-block, so for example the
  following code will not cause an infinite loop.

  ```cpp
    try{
      ...
    }
    catch(Range_error){
      throw Range_error;
    }
  ```

* The exception handler is evaluated only when an exception is thrown, so in terms
  of efficiency, as long as no exceptions are thrown, the cost of checking is
  negligible (about 3%) compared to a code with NO error checking whatsoever.
