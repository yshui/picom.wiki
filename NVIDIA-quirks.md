1. glFinish, glClientWaitSync, etc. use busy waiting, causing high CPU usage in the client (i.e. compton).
2. PresentPixmap causes high CPU usage in the server (i.e. Xorg).
3. PresentPixmap still causes tearing.
4. glXBindTexImageEXT is _extremely_ slow the first time it's called with a given pixmap.
5. Breaks apitrace, some window shows up partially blank. Bind the pixmap twice (Bind, immediate release, then immediately bind again) fix the problem.
6. Some window gets an hard to describe "ghosting" effect.
    * From slow motion shots it seems to be interleaving new and old frames (i.e. go forward 2 frame, go back 1 frame, go forward 2 frame).
    * ~Seems to be fixed by rebind the pixmap on every damage. Rebind pixmap after first bind is fast, so probably worth doing.~
    * Seems to be fixed by not using damage.
        * Indicates bug in GLX_EXT_buffer_age implementation?
7. You cannot bind-release-bind image too quickly.
    * Specifically, the below pseudo code seems to fail (at least in compton):
    ```c
    // bind
    pixmap = xcb_composite_name_window_pixmap(window_id);
    glpixmap = glXCreatePixmap(pixmap);
    texture = glXBindTexImageEXT(glpixmap);
    // release
    glXReleaseTexImageEXT(texture);
    glXDestroyPixmap(pixmap);
    xcb_free_pixmap(pixmap);
    // immediately bind again
    pixmap = xcb_composite_name_window_pixmap(window_id);
    glpixmap = glXCreatePixmap(pixmap);
    texture = glXBindTexImageEXT(glpixmap); // <- fails, blank texture
    ```
    * Turns out it's a bit more complex than that, this fails too:
    ```c
    // bind
    pixmap = xcb_composite_name_window_pixmap(window_id);
    glpixmap = glXCreatePixmap(pixmap);
    texture = glXBindTexImageEXT(glpixmap);
    // bind again before window pixmap is invalidated
    pixmap2 = xcb_composite_name_window_pixmap(window_id);
    glpixmap2 = glXCreatePixmap(pixmap2);
    texture2 = glXBindTexImageEXT(glpixmap2); // <- fails, blank texture
    ```