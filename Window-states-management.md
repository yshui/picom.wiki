# Types of window states in `picom`

## Raw window states

These are window states tracked by the X server. They might or might not be stored directly in `struct managed_win`.

<table>
<tr>
  <th> Name </th>
  <th> Description </th>
  <th> Availability in events </th>
</tr>
<tr>
  <td>Properties</td>
  <td>Window properties, the ones you can view with <code>xprop</code></td>
  <td><code>PropertyNotify</code>, only tells us if the property is changed or deleted, new property value not included</td>
</tr>
<tr>
  <td>Attributes</td>
  <td><a href="https://tronche.com/gui/x/xlib/window/attributes/#XSetWindowAttributes">Window attributes</a></td>
  <td>Unavailable, but we also don't care. Except for the backing_pixmap of the root window, which is available via property, <code>_XROOTPMAP_ID</code> or <code>_XSETROOT_ID</code></td>
</tr>
<tr>
  <td>Geometry</td>
  <td>Window size and position</td>
  <td><code>ConfigureNotify</code>, fully available</td>
</tr>
<tr>
  <td>Shape</td>
  <td>Shape of a non-rectangular window</td>
  <td><code>ShapeNotify</code>, only tells us if the shape is changed, new shape not included</td>
</tr>
<tr>
  <td>Viewability</td>
  <td>Whether a window is mapped, is viewable</td>
  <td><code>MapNotify</code> and <code>UnmapNotify</code>, fully available. But all of the other states of a newly mapped window won't be available</td>
</tr>
<tr>
  <td>Focus</td>
  <td>Whether a window has input focus</td>
  <td><code>FocusIn</code> and <code>FocusOut</code>, fully available. But also affected by the <code>_NET_ACTIVE_WINDOW</code> property, 
  so can't update in the event handler</td>
</table>

There are also states concerning relationships between windows

| Name | Description | Availability in events |
|-|-|-|
|Stacking order|The order of how windows are stacked on top of each other|`ConfigureNotify` and `CirculateNotify`, fully available|
|Hierarchy| The tree structure formed by X windows. `picom` only really cares about toplevel windows, but we still need to keep track of hierarchy changes | `ReparentNotify`, fully available. But if a previously non-toplevel window becomes toplevel, all of its other states won't be available|

## Mirrored raw states

Each of these states almost directly corresponds to a raw window state. They are stored in the `struct manage_win`.

| Name | Description | Source |
|-|-|-|
| name | ICCCM/EWMH window name | Property, `_NET_WM_NAME` and `WM_NAME` |
| g | Window geometry | Geometry |
| stacking_rank | Number of windows above current window | Stacking order |
| bounding_shape | | Shape |
| bounding_shaped | Whether the current window is Shaped | Shape |
| window_type | EWMH window types | Property, `_NET_WM_WINDOW_TYPE` |
| leader | ICCCM window group leader | Property, `WM_CLIENT_LEADER` and `WM_TRANSIENT_FOR` |
| focused | | Focus |
| class_instance, <br>class_general | ICCCM window classes | Property, `WM_CLASS` |
| role | ICCCM window role | Property, `WM_WINDOW_ROLE` |
| opacity_prop | Desired opacity of window | Property, `_NET_WM_WINDOW_OPACITY` (not in EWMH),<br>can be set on the WM frame, or on the client window |
| frame_extents | Size of the window manager frame | Property, `_NET_FRAME_EXTENTS` |
| prop_shadow | Whether a shadow is desired for this window | Property, `_COMPTON_SHADOW` |

## Derived window states

These states are derived from raw X states.

### Not user controlled

These states aren't influenced by the user directly

| Name | Description | Source |
|-|-|-|
| state | Mostly correspond to X window states (mapped/unmapped/etc.),<br>but because of fading, also includes transitional states | Viewability |
| mode | Whether the window is transparent, frame transparent, or completely opaque | Property, and window pixel format |
| in_openclose | Whether the window is in open/close state, in other words,<br>whether the window is mapped for the first time, or just destroyed. | Viewability |
| opacity | Current window opacity | `state`, and fading progress |
| opacity_target | Target window opacity | `state` (??) |

### DBus states

User can change this states via DBus

* fade_force
* shadow_force
* invert_color_force

### Option based

* corner_radius (#480)

#### Rule based

| Name | Description | Source |
|-|-|-|
| opacity_is_set,<br>opacity_set| user defined opacity value | `opacity-rule` option |
| 

#### Indirectly rule based

These states are influenced by rules

| Name | Description | Source |
|-|-|-|
| widthb, heightb | Window size, including the shadow if there is one | Geometry, Property, shadow_exclude |

