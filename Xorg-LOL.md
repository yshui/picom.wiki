* There are pages that guarantee you xcb and xlib works together. NO THEY DO NOT!
    1. If you for example let xcb manage the event queue, everything will break down. Xlib will kill your program on any error reply from X server.
* In the shape extension, you can specify the shape of a window using a bitmap, but you can't get that bitmap back! You can only get rectangles! Meaning you will get thousands of rectangles of a circle shaped window. (100x the amount of data sent).
    1. Lots of the X protocol shows how limited the machines were back when X11 is designed. But there are also things like this. 
* If there are 10 ways to do something, X will do all 10, poorly, then add in some extras.
    1. And all 10 ways will be missing bits and pieces so you can't just use one of them, you have to use all of them.
    2. Examples: the input system, the event system.
* Documentation is a joke.
    1. Open any xcb man page, and you will see long lists of `TODO: NOT YET DOCUMENTED.`
    2. The description is often as vague as possible, with important details left out.
* Bugs
    1. Race conditions in event handling cause screen freeze when using compton