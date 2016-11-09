A rule describes when a target must be generated.

In the simplest case, a rule connects a 'source' to a 'target' by means of a 'recipe'. That is, a 'recipe' (an instance of an action) expresses how a target is built from the given source(s):

```python
class exe(rule):
  recipe = action('compile', 'c++ -o $(<) $(>)')

exe('hello', 'hello.cc')
```

This instructs the build logic that, to build the 'hello' target from 'hello.cc', `c++ -o hello hello.cc` has to be invoked.

However, much more advanced cases are possible, where a rule is defined to build an abstract target, such as a library.

```python

library('some', ['a.cc', 'b.cc'], property=value)
```
This provides instructions for building 'library' 'some'. Depending on the target platform as well as property values (which either are coded into the build script or come from the command-line), this may build 'libsome.a', 'libsome.so', 'some.dll', etc., using different recipes. It is expected that most of such rules are provided by Boost.Build, and are already coded to detect and support a wide range of platforms and compilers.

