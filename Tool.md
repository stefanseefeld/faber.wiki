A tool provides an (object-oriented) abstraction that encapsulates (certain) actions.

* A tool defines one or more actions (without necessarily implementing them)
* Tools can form class hierarchy, so a specialized tool may override (or implement) actions
* Tools may be instantiated to configure certain parameters (such as paths or options).

## Examples

Define an abstract "compiler" tool, offering two actions to "compile" and "link":

  ```python
  class compiler(tool):
    compile = action()
    link = action()
  ```
Implement this by a "gxx" and a "clangxx" tool:

  ```python
  class gxx(compiler):
    compile = action('g++ -c -o $(<) $(>)')
    link = action('g++ -o $(<) $(>)')

  class clangxx(compiler):
    compile = action('clang++ -c -o $(<) $(>)')
    link = action('clang++ -o $(<) $(>)')
  ```
Define rules using the abstract compiler:

  ```python
  class obj(rule):
    recipe = compiler.compile

  class exe(rule):
    recipe = compiler.link
  ```
Bind target to source using the above rule

  ```python
  obj('hello.o', source='hello.cpp')
  exe('hello', source='hello.o')
  ```
Instantiate compilers in a config file:
  ```python
  cxx11 = gxx(options=['-std=c++11'])
  cxx98 = gxx(options=['-std=c++98'])
  ```
...and finally select one of the two in the build invocation:

  `$ .../bjam --tool=compiler=cxx11`

(Of course, the tool should make some effort to come up with reasonable defaults so everything should work even if
 a user doesn't write a config file and doesn't provide an explicit choice of tool on the command line.)