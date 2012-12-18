# Basic implementation

Using something like https://gist.github.com/4326157 as the globals dictionary, it is possible to receive notifications any time a global variable is assigned, accessed, or deleted.  When a variable is declared as `interactive`, add it to the list of watched variables.  Keep track of things that depend on the variable, and when a message comes through that it has been updated, then update the things depending on the variable.

## Issues

* We cannot tell if a mutable value is changed, only if a new value is assigned to a variable name.  For example, we can tell if `x=[1,2,3]` is done, but we can't tell when `x[2]=100` is done.
* Because the `locals()` dict is not live, in the sense that changing a local variable will not trigger a dictionary access, this logic doesn't work on local variables.  In Python 2.x, you can add an `exec ""` to the beginning of a function to force locals to go through the dictionary, but that won't work in Python 3.x.  See http://stackoverflow.com/questions/8028708/dynamically-set-local-variable-in-python, for example.

# Example syntax

## A control directly representing a variable

```python
x=1
Slider('x')
```
produces a slider that represents the value of x.  The slider's javascript view registers to receive updates about the variable x.  The Slider representation also registers on the python side for a message to be sent when x is updated.

## An expression involving an interactive variable

Make an `interactive` object that has a custom attribute accessor so that `interactive.c` will register to get notifications for updates to the global variable `c`.  Then the above example could be done as:
```python
x=1
Slider(interactive.x)
```
This gets a little tricky since sometimes you want `interactive.c` to be the actual value of `c`, as in `plot(interactive.c*x^2, (x,-3,3))`.  You could do an AST transformation on any expression with an interactive variable, like `plot(interactive.c*x^2, (x,-3,3))`, to transform it to something like `lambda c: plot(c*x^2, (x,-3,3))`, and then call the function every time `c` is updated.  But what if you actually had multiple expressions that depended on `c`, like:
```python
g=plot(interactive.c*x^2, (x,-3,3))
g+=plot(sin(x), (x,-3,3))
g.show()
```
Or worse, suppose the first line was `g+=plot(interactive...)`.  Rerunning the line causes too many side effects.

So maybe instead of trying to guess which code you want to rerun, you should force the user to specify blocks of code that should be run when the variable is updated.  One way to do this is to go back to functions, reminiscent of the current interact system:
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
