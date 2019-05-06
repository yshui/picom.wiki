## Capture a trace

It's sometimes helpful to know exactly what compton is trying to render. To capture that information, you can use tools like [apitrace](https://github.com/apitrace/apitrace) or [RenderDoc](https://github.com/baldurk/renderdoc).

Here is a brief instruction about using apitrace.

To capture a trace with apitrace, you simply start compton by prepending `apitrace trace` to your compton command. For example, if you start compton by run `compton`, you should instead run `apitrace trace compton`.

After you finish, quit compton, and you will find a file named `compton.trace` in the current directory. That's what you need to upload.

**!!IMPORTANT!!**: Capturing a trace essentially **records your screen**. So try not to include anything that's not relevant to the bug. Also try to keep it short to minimized the size fo the trace file.