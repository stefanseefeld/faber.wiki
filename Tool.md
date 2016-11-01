A tool provides an (object-oriented) abstraction that encapsulates (certain) actions.

* A tool defines one or more actions
* A tool subclass may _implement_ an abstract tool base class (e.g. "gcc" derives from "compiler")
  While the build file may express its rules using abstract actions such as "compiler.compile", the user may specify "gcc" as compiler, causing "compiler.compile" to be substituted by "gcc.compile" in all rules.
* Tools may be initialized with specific parameters (paths, default options, etc.) in a global config file.

## Examples

* Define an abstract "compiler" tool, offering two actions to "compile" and "link":

  ```python
  class compiler(tool):
    compile = action()
    link = action()
  ```
* Implement this by a "gcc" and a "clang" tool:

  ```python
  class gcc(compiler):
    compile = action('g++ -c -o $(<) $(>)')
    link = action('g++ -o $(<) $(>)')

  class clang(compiler):
    compile = action('clang++ -c -o $(<) $(>)')
    link = action('clang++ -o $(<) $(>)')
  ```
* Define rules using the abstract compiler:

  ```python
  class obj(rule):
    recipe = compiler.compile

  class exe(rule):
    recipe = compiler.link
  ```
* Bind target to source using the above rule

  ```python
  obj('hello.o', source='hello.cpp')
  exe('hello', source='hello.o')
  ```
* Select the compiler in the build invocation:

  `$ .../b2 compiler=gcc`