# Yonder for the Omarchy bar

Talk to your Claude Code agents by voice with [Yonder](https://yonder.so). This plugin puts Yonder in the Omarchy bar.
A click opens the Yonder panel, in the colors of your theme.

![The Yonder panel under the Omarchy bar](https://github.com/heyyonder/omarchy-yonder/releases/download/v1.2.0/panel-tokyo-night.png)

## Install

```sh
omarchy plugin add https://github.com/heyyonder/omarchy-yonder --enable
```

Left click shows or hides the Yonder panel. Right click starts or ends a call. Middle click pairs a phone.

The plugin needs the Yonder app, version 3.0.1368 or later, and `xdg-terminal-exec` (Omarchy includes it). Without
the app, click the icon in the bar: a terminal shows the installer command of yonder.so and runs it after you press
Enter. The installer adds a user service, an autostart entry, and two blocks to `~/.config/hypr/bindings.lua`: the key
Super + Y for a call, and a window rule for the panel.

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
