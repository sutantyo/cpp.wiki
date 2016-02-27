Namespace rules

An actual production code would consist of multiple parts, which in C++ land
is often referred to as modules.
In this context, a module means a single compilation unit,
consisting of a header and the source (implementation), although it should be
noted that as far as I know there is no mention of a module in C++ standards.
Stroustrup defined it as "a set of related procedures with the data they manipulate",
and his rule is
> _Decide which modules you want; partition the program so that data is hidden within modules_
