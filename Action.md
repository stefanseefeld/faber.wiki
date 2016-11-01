An action is something that is performed in order to (re-)generate a 'target'.

* Actions may use...
  - command strings (executed in some platform-specific shell)
  - python callables

* Actions may be 
  - bound to rules (and be invoked whenever a given target needs
    to be built)
  - called explicitly ('imperatively'), thus allowing composition of actions.

* Actions have names
* Actions may not be implemented (more on this in the context of [[tools|Tool]])

## Examples

* define some actions

  (note that command strings refer to 'arguments' using built-in
   variable names $(1), $(2), etc.. $(<) and $(>) are synonyms 
   for $(1) and $(2) respectively, which represent 'target' and 'source')


  ```python
  compile = action('c++.compile', 'c++ -c -o $(<) $(>)')
  link = action('c++.link', 'c++ -o $(<) $(>)')
  ```
* define rules to compile and link C++ code

  ```python
  class obj(rule):
    recipe = compile
  ```
* this demonstrates how to compound actions

  ```python
  def link_with_logging(target, source):
    # this is just an ordinary Python function 
    # taking a 'target' and a 'source' argument
    print('before linking', target, source)
    # call the previously defined 'link' action explicitly
    link(target, source)
    print('after linking')

  class exe(rule):
    recipe = action('link_with_logging', link_with_logging)
  ```
* bind target to source using the above rule

  ```python
  obj('hello.o', source='hello.cpp')
  exe('hello', source='hello.o')
  ```
