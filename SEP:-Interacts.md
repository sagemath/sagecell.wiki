# Draft

This is being edited a lot right now.


## Principles of design

* Updates should be done via a pull model rather than a push model.  In other words, an update is only done if the user/client requests it.
  - the front end should know what variables each output area depends on
  - the front end only needs to request updates for output regions that are in view
  - somewhere on the server, there should be some sort of dictionary mapping output regions to functions
  - if a client goes down or something, no big deal---they just won't request updates
* 

# Classes

Classes provide a great way to have both a small self-contained namespace and chunks of code.   We can provide a class decorator to set up the event messaging.
```python
var('t')
@interact
class F(object):
    x,y=(1,2)
    def right_panel(self):
        plot(self.x*sin(self.y*t), (t,-3,3))
        slider('self.x')
    def left_panel(self):
        interactive_point(('self.x', 'self.y')) # a small div that picks 2d coordinates
f=F()
table([[f.right_panel, f.left_panel]])
```
* the class decorator:
   - analyzes each function to determine which attributes (or maybe just dynamic attributes) it references (we could also have a method decorator to explicitly indicate dependencies).  These attribute names are stored as a set as an attribute of the method.
   - sets up an event system so that 

* when a method of `f` is called:
  - an output id is generated and set up as the default output div for all output.  The dependent variables are sent along with the output id.
  - an update function is registered (actually the same function), with the output id as a key
  - the method is called

* 

* an event trigger system is set up so that any attempt to set the attribute will call a list of registered callbacks
* Each method is analyzed to see which class attributes it accesses; the method is added as a callback on the attribute's callbacks
* a server-side IPython message callback is registered for update messages for the class attributes
* inside of the methods, the `slider` and `interactive_point` objects create javascript controls that will send back update messages for the appropriate variables

When a control (like the slider) is changed, an appropriate update message is sent back to the server, and then appropriate callbacks are called on the server.

TODO: somehow the callbacks on the server need to know how to tell the client where to put their output and updated controls


In fact, the current `@interact` can be reimplemented as such a class, so that 
```python
@interact
def f(a=(0,1), b=x^2*y):
    print a*b
```
gets transformed to something like
```python
@interact
class g(object):
    a=0
    b=x^2*y
    def controls(self):
        slider(self.a, (0,1))
        expressionbox(self.b,x^2*y)
    def output(self):
        print self.a*self.b
g()
```

A disadvantage of this method is that the output still must be completely regenerated.  There should at least be some shortcuts so that plots don't have to be completely regenerated, but just differences can be sent.

# Global scope

Using something like https://gist.github.com/4326157 as the globals dictionary, it is possible to receive notifications any time a global variable is assigned, accessed, or deleted.  When a variable is declared as `interactive`, add it to the list of watched variables.  Keep track of things that depend on the variable, and when a message comes through that it has been updated, then update the things depending on the variable.

## Issues

* We cannot tell if a mutable value is changed, only if a new value is assigned to a variable name.  For example, we can tell if `x=[1,2,3]` is done, but we can't tell when `x[2]=100` is done.
* Because the `locals()` dict is not live, in the sense that changing a local variable will not trigger a dictionary access, this logic doesn't work on local variables.  In Python 2.x, you can add an `exec ""` to the beginning of a function to force locals to go through the dictionary, but that won't work in Python 3.x.  See http://stackoverflow.com/questions/8028708/dynamically-set-local-variable-in-python, for example.

## Example syntax

## A control directly representing a variable

```python
c=1
Slider('c')
```
produces a slider that represents the value of `c`.  The slider's javascript view registers to receive updates about the variable `c`.  The Slider representation also registers on the python side for a message to be sent when `c` is updated.

## An expression involving an interactive variable

Make an `interactive` object that has a custom attribute accessor so that `interactive.c` will register to get notifications for updates to the global variable `c`.  Then the above example could be done as:
```python
c=1
Slider(interactive.c)
```

### Strings

If you have an expression which depends on `c`, or a list of expressions that should be updated when `c` is changed, you could do something like
```python
interactive('plot(c*x, (x,-3,3))')
```
(internally, this would be compiled to an AST and tagged with the variables used so that anytime a variable was updated, the expression was reevaluated)

### Functions

You could use an explicit function to encapsulate an update block, reminiscent of the current interact system:
```python
@depends('c')
def _(c):
    g=plot(c*x^2, (x,-3,3))
    g+=plot(sin(x), (x,-3,3))
    g.show()
```
or even just
```python
@interact
def _(c=interactive.c):
    ...
```

### Cell magics

You could also use a cell magic:
```
%%interact
g=plot(interactive.c*x^2, (x,-3,3))
g+=plot(sin(x), (x,-3,3))
g.show()
```
and the cell would be reevaluated whenever an interactive variable inside of it changed (we could get at this via inspecting the code with an AST transformer, then setting some flag if we found an interactive object).

### AST transform
You could even *always* do an AST transform looking for interactive variables, rather than just when the cell magic is specified.  The convention would be that a cell is rerun anytime an interactive variable is updated.

You'd have to be careful to be aware of side effects.  For example, if you had 
```python
l.append(interactive.c)
```
You'd also have to be aware that cells that used results of interactive computations without themselves being interactive wouldn't be updated, unless of course you used interactive.* in the affected cell.

Having an always-on AST transformer provides nice convenience for interactive objects, but could mess up things if you want something that has a more restricted scope, like the `@interact` function scoping above.  On the other hand, you could determine if the interact control was being used in the global namespace or in a function scope or in a class scope, and just rerun the code associated with the cell, function, or class, as appropriate.  That might be getting too magic now, though.

# Overall thoughts

## Global scope
It seems that having a function that takes a code string (and a corresponding cell magic) might be the way to go: 

* the `interactive("code")` function reruns the code string if any variable in it is changed.  Arguments can restrict which variables we look at, how often it can be rerun, etc.
* the `%%interact` cell magic just wraps the cell in `interactive()`, passing magic arguments to the interactive function
* the function and magic could take a special namespace name instead of using the global namespace.

## Smaller scope

Sometimes we want to restrict the namespace; we don't want to pollute the global namespace with our interactive variables.  We have three scoping mechanisms within python: module, class, and function.  Additionally, we could explicitly use a dictionary for a namespace (i.e., set this when execing the string of code).

### Exec dictionaries

We could explicitly specify a dictionary (with event hooks, like above) to use for the globals/locals when doing `interactive()`.

### Sage interacts
The current Sage interacts provide a nice way to have limited scope.  With Sage interacts, 
```python
@interact
def f(n=(0,1)):
    print n
```
defines some controls for manipulating `n`, and every time `n` is updated by changing the control, the function is rerun with the new `n` value.  A disadvantage of this approach is that there is a definite input and definite output region---it's not easy to mix the two (to have an interactive graph, for example).

### Traits

I'm not an expert on Traits, but the system basically uses the class scope to restrict dynamic variables and the class special functions to create an event system for changes in class variables.

### Class scope
