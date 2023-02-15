ChromeOS uses a display server based upon Wayland, known as [Exo](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/components/exo). The Exo server is nonfunctional for use with 3rd party apps on ChromeOS/i686, which went EOL/AUE with Milestone 58. Milestones 91 and newer on x86_64, armv7l, and aarch64 have been confirmed to work with 3rd party applications.

Please note that the Exo Wayland server has limitations. It does not support _wl_compositor version 4_, like other Wayland compositors in other Linux distributions, e.g., Gnome's Mutter, Sway, and KWin.

Wayland applications that are ok with _wl_compositor version 3_ can run directly on the Exo Wayland server. Otherwise, Wayland and X11 applications need to use a proxy application called [sommelier](https://chromium.googlesource.com/chromiumos/platform2.git/+log/HEAD/vm_tools/sommelier), which Chromebrew distributes in the sommelier package. The sommelier package also requires the use of Xwayland to run X11 applications, just like in other linux distributions.


Environment variables:

```
DISPLAY (This sets the X11 Display instance, and defaults to :0)
WAYLAND_DISPLAY (This sets the Wayland Display instance, and defaults to wayland-0)
GDK_BACKEND (This sets the default display environment for gtk3/4 applications. It can be either x11 or wayland)
CLUTTER_BACKEND (This sets the default display environment for clutter applications. It can be either x11 or wayland)
```