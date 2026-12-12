# Loor releases

Downloads for Loor, the desktop app that translates and dubs video. This repository holds no source
code, only what is handed out.

## The app

Installers are on the [Releases](../../releases) page, under tags named after the app version
(`v0.1.0`). Download the one for your computer. On first start the app asks for your licence file.

## Plugins

Optional parts of the app that are too large to ship inside it. Install them from the app's
**Plugins** page, which offers the ones made for your computer. You can also download the file from
its release (tags named `plugin-<part>-<version>-<build>`) and drop it on that page.

- **Voice removal**: takes the original voices out of the soundtrack, so the dub plays over the
  film's own music and effects. It contains Python, PyTorch and Demucs with its model, each under
  its own licence (inside the plugin), and runs on your computer with no network.

Every plugin is signed. The app checks the signature and the checksum of the whole file before
installing anything, and refuses a file that was changed or not made by us.

`plugins/index.json` is the list the app reads. It is updated by the release scripts; do not edit it
by hand.
