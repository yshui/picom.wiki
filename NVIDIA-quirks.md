1. glFinish, glClientWaitSync, etc. use busy waiting, causing high CPU usage in the client (i.e. compton).
2. PresentPixmap causes high CPU usage in the server (i.e. Xorg).
3. PresentPixmap still causes tearing.
4. glXBindTexImageEXT is _extremely_ slow the first time it's called with a given pixmap.