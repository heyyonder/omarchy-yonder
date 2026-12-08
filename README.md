# Yonder for the Omarchy bar

Talk to your Claude Code agents by voice with [Yonder](https://yonder.so). This plugin puts Yonder in the Omarchy bar.
A click opens the Yonder panel, in the colors of your theme.

![The Yonder panel under the Omarchy bar](https://github.com/heyyonder/omarchy-yonder/releases/download/v1.2.0/panel-tokyo-night.png)

## Setup

The plugin needs the Yonder app, version 3.0.1368 or later. The plugin does not install the app. Install it yourself
from [yonder.so/download](https://yonder.so/download/#linux) before you enable the plugin. The installer of the app adds
a user service, an autostart entry, and a window rule for the panel to `~/.config/hypr/bindings.lua`.

The widget also uses `xdg-open` and `xdg-terminal-exec`, which Omarchy includes. Without the app, the icon shows "!",
and a click opens the download page in the browser.

## Install

```sh
omarchy plugin add https://github.com/heyyonder/omarchy-yonder --enable
```

Left click shows or hides the Yonder panel. Middle click pairs a phone.

## Remove

```sh
omarchy plugin remove so.yonder.bar
```

To remove the Yonder app too, with its service and its lines in `bindings.lua`:

```sh
yonder uninstall
```

## License

MIT. The license covers this plugin only, not the Yonder app.
