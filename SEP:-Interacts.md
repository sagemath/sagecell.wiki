Here is some example syntax:

```python
x=1
Slider('x')
```
produces a slider that represents the value of x.  The slider's javascript view registers to receive updates about the variable x.  The Slider representation also registers on the python side for a message to be sent when x is updated.

Another idea:

```python
x=1
interactive.x
```
`interactive` registers updates for 'x' and evaluates to the value of x.  Somehow, we need to reevaluate expressions based on these values, so `plot(sin(interactive.c^2*x), (x,-3,3))` should be reevaluated whenever x changes.
