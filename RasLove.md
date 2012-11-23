You want to make [Love2D games?](https://love2d.org/)

    ==== rasLove help
    ./rasLove project path   	Create a new love2d project at path
    ./rasLove state path name	Create a new love2d project at path
    ./rasLove help           	Print this help

Here is some sample usage:

    ./rasLove testproject ../myProject

Then your first ``state`` will be created in ``../myProject/index.lua``. A state have the following callbacks:
* ``onEnter()``
* ``onLeave()``
* ``draw()``
* ``update(dt)``
* ``mousereleased(x, y, button)``
* ``mousepressed(x, y, button)``
* ``keyreleased(key)``
* ``keypressed(key)``
* ``focus(f)``

To switch state you must use: ``State.goTo()``
