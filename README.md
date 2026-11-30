# Yonder for the Omarchy bar

[Yonder](https://yonder.so) lets you talk to your Claude Code agents by voice, on the computer or from the phone.
This plugin puts Yonder in the Omarchy bar.

- The bar shows the agents that run (`3`), wait on you (`?1`) or have new results (`✓2`).
- The icon is red during a call.
- Left click starts or ends a call. Right click opens Yonder. Middle click shows the QR code that pairs a phone.

## Install

```sh
omarchy plugin add https://github.com/heyyonder/omarchy-yonder --enable
```

The plugin needs the Yonder app. Without it, the bar shows the icon and `!`. Click it: a terminal shows the installer
command of yonder.so and runs it when you press Enter. The Yonder installer also adds this plugin, so a computer that
has Yonder already has the widget.

## Remove

```sh
omarchy plugin remove so.yonder.bar
```

To remove Yonder too, run `yonder uninstall`.

## How it works

The plugin is one QML file, `BarWidget.qml`. Every 3 seconds it runs `~/.local/bin/yonder status`, which reads the
state from the Yonder bridge on `127.0.0.1:7787`. A click runs `yonder call`, `yonder open` or `yonder pair`. The
plugin itself opens no network connection and downloads nothing. The one shell is the install terminal: only when
Yonder is missing, a left click opens `xdg-terminal-exec` with the command
`curl -fsSL https://download.yonder.so/install.sh | bash`, and the command runs only after you press Enter.

## Dependencies

- The Yonder app for Linux, from the install terminal of the widget or from `yonder.so`. Its own terms apply to it.
- `xdg-terminal-exec`, which Omarchy installs, for the pairing terminal.

## License

MIT. See [LICENSE](LICENSE). The license covers this plugin only, not the Yonder app.
