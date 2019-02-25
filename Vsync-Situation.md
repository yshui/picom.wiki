Here is a document explaining what is the best way to get vsync with compton.

## xrender backend

_None_ of the vsync methods work. If you get vsync with one of the vsync methods, that's probably because you are _lucky_, not because the vsync method is working as intended.

The only way to possibly get vsync with xrender backend is to use the new experimental xrender backend, which you can do by passing `--experimental-backends` flag to compton.

The new xrender backend uses the [Present extension](https://cgit.freedesktop.org/xorg/proto/xorgproto/tree/presentproto.txt) for vsync. This (seems to) work with most of the open source drivers. Unfortunately, while the NVIDIA driver supports Present, it doesn't work properly to prevent tearing.

### Present extension test results

| Driver | Results |
|--------|---------|
| modeset | Error: Failed to get GBM bo for flip to new front |
| Intel | Works |
| AMDGPU | Works? |

## glx backend

Use `vsync = opengl-swc`. This is the only option that _can_ work. It should work if you have a reasonable graphic driver. `opengl-mswc` is an alias to `opengl-swc`.

## Exceptions

Vsync probably won't work very well with multiple monitors. If you have two monitors with different refresh rates, vsync _definitely_ won't work.

There might be solutions, like create one window for each monitor and render to them separately. No idea if anything will work at the moment.