## [REPOSITORY_NAME]

[REPOSITORY_DESCRIPTION]

[![Get it on GNOME Extensions](get-it-on-gnome-extensions.png)]([DOWNLOAD_LINK])

## Packing the extension

```sh
gnome-extensions pack --out-dir=./dst --force ./src
```

## Install the extension

```sh
gnome-extensions install --force ./dst/[EXTENSION_ID]@pauloimon.shell-extension.zip
```

## Testing the extension

You may need [`mutter-devkit`](https://gjs.guide/extensions/development/creating.html#wayland-sessions) installed on your system.

```sh
dbus-run-session gnome-shell --devkit --wayland
```
