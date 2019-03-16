1. glFinish, glClientWaitSync, etc. use busy waiting, causing high CPU usage in the client (i.e. compton).
2. PresentPixmap causes high CPU usage in the server (i.e. Xorg).
3. PresentPixmap still causes tearing.
4. glXBindTexImageEXT is _extremely_ slow the first time it's called with a given pixmap.
5. Breaks apitrace, some window shows up partially blank. Bind the pixmap twice (Bind, immediate release, then immediately bind again) fix the problem.
6. Cont. from (5), if we don't bind the pixmap twice, some window will get an hard to describe (and hard to see) "ghosting" effect.
    * From slow motion shots it seems to be interleaving new and old frames (i.e. go forward 2 frame, go back 1 frame, go forward 2 frame).
    * After the first bind, rebinding the pixmap is actually really fast. So this is a driver quirk we could handle without losing to much performance.