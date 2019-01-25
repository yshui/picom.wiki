1. glFinish, glClientWaitSync, etc. use busy waiting, causing high CPU usage in the client (i.e. compton).
2. PresentPixmap causes high CPU usage in the server (i.e. Xorg).
3. PresentPixmap still causes tearing.
4. Playing a video in the background, can give foreground windows can a visible tear. The tear shim aligns with the boundary of the video being played. Probably an interaction between Compostie and Xv.