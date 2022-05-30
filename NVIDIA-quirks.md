1. glFinish, glClientWaitSync, etc. use busy waiting, causing high CPU usage in the client (i.e. picom).
2. Doesn't implement the Present extension, or DRI3. 
4. glXBindTexImageEXT is _extremely_ slow the first time it's called with a given pixmap.
5. Breaks apitrace, some window shows up partially blank. Bind the pixmap twice (Bind, immediate release, then immediately bind again) fix the problem.
7. NVIDIA doesn't like pixmaps with multiple names
   * Using XComposite, you can name a window's pixmap multiple time, basically giving a single pixmap multiple "names". Trying to bind pixmap to GL texture with other than its first "name" results in error.
   * Perfectly fine with other drivers.
   * Workaround used in picom: [377c06eb0d6780c0802fdb558c2c9a612d871c97](https://github.com/yshui/picom/commit/377c06eb0d6780c0802fdb558c2c9a612d871c97)