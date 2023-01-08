debug note:

compile-schemas (at extension dir)
```bash
glib-compile-schemas schemas
```
// will generate schemas/gschemas.compiled

<br>

open extension (from cli)
```bash
gnome-extensions prefs improved-workspace-indicator@michaelaquilina.github.io
```

see log:
```shell
journalctl -f -o cat /usr/bin/gnome-shell
```