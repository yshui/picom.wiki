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
7. NVIDIA doesn't like pixmaps with multiple names
   * Using XComposite, you can name a window's pixmap multiple time, basically giving a single pixmap multiple "names". Trying to bind pixmap to GL texture with other than its first "name" results in error.
   * Perfectly fine with other drivers.
   * (Solving this problem adds quite a bit complexity to compton. Although those complexities have other advantages)