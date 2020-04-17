## Verbose log

If you are going to attach a log file, it would be helpful if the log file actually includes relevant information. By default only warnings and errors are logged by compton, so it's really hard to deduce what compton is doing behind the scene.

To increase the verbosity of compton's log, pass the `--log-level=debug` option. This is usually enough. However, if your issue is rendering related (e.g. visual artifacts), you should probably use `--log-level=trace`. Be care, since the trace log level generates *a lot* of logs, up to several MBs per minute.

## Get a stack trace

Normally, you can get a stack trace by running the program in `gdb`, then run the `backtrace` gdb command. However, since picom takes over your screen, your screen won't be updated when picom is suspended by `gdb`. This can be a little bit confusing, but you can still type commands blindly and `gdb` will respond.

Alternatively, if you are reporting an issue for the experimental backends, you can run `picom` with the `--debug-mode` option, which stops picom from taking over your screen. This option changes the behaviour of `picom` slightly, so your issue might become unreproducible.

Note, to get a stack trace with useful information, you have to build picom with debug information. You can do that by adding `--buildtype=debug` to `meson configure`.

## Capture a trace

It's sometimes helpful to know exactly what picom is trying to render. To capture that information, you can use tools like [apitrace](https://github.com/apitrace/apitrace).

Here is a brief instruction about using apitrace.

To capture a trace with apitrace, you simply start picom by prepending `apitrace trace` to your picom command. For example, if you start picom by run `picom`, you should instead run `apitrace trace picom`.

After you finish, quit picom, and you will find a file named `picom.trace` in the current directory. That's what you need to upload.

**!!IMPORTANT!!**: Capturing a trace essentially **records your screen**. So try not to include any sensitive information, or anything that is irrelevant to your issue. Also try to keep it short to minimized the size of the trace file.