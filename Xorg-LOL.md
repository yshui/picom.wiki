1. There are pages that guarantee you xcb and xlib works together. NO THEY DO NOT!
    1. If you for example let xcb manage the event queue, everything will break down. Xlib will kill your program on any error reply from X server.
2. Documentation is a joke.
    1. Open any xcb man page, and you will see long lists of `TODO: NOT YET DOCUMENTED.`
    2. The description is often as vague as possible, with important details left out.
3. Bugs
    1. Race conditions in event handling cause screen freeze when using compton