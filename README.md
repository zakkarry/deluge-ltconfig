# ltConfig

ltConfig is a plugin for [Deluge](http://deluge-torrent.org) that
allows direct modification to libtorrent settings and has preset support.

This plugin adds a preference page to both GtkUI and WebUI.

The current major version is 2.x. It targets Deluge 2.x and Python 3.
If you have an older version of Deluge, please use v0.3.1.

WARNING: Modify settings at your own risk!

## Why use this fork?

This plugin has been "passed down" twice to other developers, and as a moderator and Python developer, myself, it landed in my hands after mhertz (another moderator on the Deluge forums) saw what I was doing with libtorrent settings.

If you wish to understand, in detail, what the most effective settings do, you can visit my post which gives layman descriptions of their function and suggested values and the hardware (as context) for which they were applied.

## Proper Tuning and Profiles

I maintain a post on Deluge's Official Forums that documents (in laymans' terms) what each available option in the latest version of ltConfig affects. If you wish to adjust these settings yourself, please take a look at my post @ [**[TUNING] ltConfig Settings and Explanations @ forum.deluge-torrent.org**](https://forum.deluge-torrent.org/viewtopic.php?t=56921)

> **Warning: Newer 2.x versions of libtorrent-rasterbar do not utilize disk caching, and settings related to disk caching in ltConfig and "Cache" preferences are not adhered too. Memory mapping is instead used, and this can easily result in large torrents utilizing far more memory and being less performant when certain tweaks are applied. I suggest if you want the best performing version of Deluge or qBittorrent, that you use a version with libtorrent v1.2.19 or above.**

> **Note: For qBittorrent users, there is a screenshot of the Advanced options tab with the equivilant settings available applied. Both Deluge and qBittorrent use the same library "libtorrent-rasterbar", so the options that qBittorrent reveals can be applied in the same way. Some units of measurement are just different.**

If you are interested in the official documentation for the settings available in libtorrent-rasterbar, a much more technical "programmers" write-up is available at the [libtorrent-rasterbar manual](https://www.libtorrent.org/reference-Settings.html).

> **Currently, there are no known settings other than those disk caching settings in ltConfig which are not properly named. If you find that any become deprecated or removed, please make a GitHub Issue here on this repository so I can update the plugin.**

## Building from Source

To build this plugin, you'll need [Python](https://www.python.org/) and the `setuptools` module. Instructions for installing `setuptools` can be found at the [official package installation tutorial @ Python.org](https://packaging.python.org/tutorials/installing-packages/#install-pip-setuptools-and-wheel).

**To build the plugin, run:**

```bash
python setup.py bdist_egg
```

This will produce a `dist` directory in the source's working directory containing the `.egg` plugin file.

## Installation

1. **Simply place the .egg in the plugins folder of the daemon's `%APPDATA%` or `.config` folder of the `$HOMEDIR` if on Linux.**

1. **If you are connecting to Deluge remotely, via the Thin Client, it is also necessary for you to do this same process locally on your machine running the Thin Client in order to access the plugin and its settings remotely.**

1. **Once you have completed, either refresh the plugins' options page in "Edit->Preferences" or restart Deluge**

1. **Check the box next to `ltConfig`**

1. **Hit "Apply" and then "OK". Reopen "Preferences" to ensure that the plugin has loaded successfully.**

1. **Begin modifying your libtorrent-rasterbar settings! (Once again, a write-up of the most applicable settings to performance is available on my post at Deluge's Forums.**

   - [**[TUNING] ltConfig Settings and Explanations @ forum.deluge-torrent.org**](https://forum.deluge-torrent.org/viewtopic.php?t=56921)
