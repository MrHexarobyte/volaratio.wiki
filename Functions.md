# STARTING THE PROGRAM 🎞️
To start the program, first create a Renderer using this snippet: \
`app = Renderer()` \
now, run your renderer. \
`app.run()`

This is all you need to start up the engine. Now you can add objects and other types of things in between these 2 lines of code.

# CREATING OBJECTS 🟥
You can create objects by appending object constructors to the `Renderer.objects.append()` snippet.
Here is a working example:

```python
from volaratio import *
app = Renderer()

app.objects.append(Cube3D(app,pg.Color("red"), [0,0,0] , 1))
app.run()
```
This creates a 3D Cube colored red, in the x,y,z coordinates of `0,0,0`, with a default size of 1.

_🟥 More about Object Constructors 🟥_


# RUNNING SIDE CODE 💫
Lets say you have some really cool code you want to run during the app is running:
```python
def running():
    while True:
        key = pg.key.get_pressed()
        if key[pg.K_SPACE]:
            print('Pressed Space!')
```

You can easily run this with the application using the ``Renderer.addfunc()`` function.
Here is a working example of this:

```python
from volaratio import *
app = Renderer()

app.objects.append(Cube3D(app,pg.Color("red"))) # Ya dont need this, just so the application isnt just an empty void.


def running():
    while True:
        try:
            key = pg.key.get_pressed()
            if key[pg.K_SPACE]:
                print('Pressed Space!')
        except pg.error:
            pass

app.addfunc(running)
app.run()
```
---
Also, if you have noticed it, you need to add a basic error sorting, Because the function still runs for one more time before exiting, so it gives an error. If you dont want this, do as shown. If you do not care, you can delete the  ``try`` statement and ``except`` statement.