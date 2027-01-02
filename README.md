# essentials

The default package repository for [okOS](https://github.com/noah-kl/okos).
okOS's package manager, `pkg`, and the Software app use it out of the box:

```
pkg update
pkg search
pkg install dash toybox
```

## Layout

- `index`: the package list, one stanza per package (name, version,
  summary, dependencies, architecture, permissions, size, SHA-256, file).
- `index.f48a0d83ca3f4c77.sig`: an ECDSA P-256 signature of `index` (SHA-256,
  DER) with the key below, whose SHA-256 begins with the digits in the name.
- `index.sig`: the same with the key used until 2 January 2027, for okOS 0.9.52
  and older. It will go away.
- `packages/`: the `.okp` packages, plus anything a package's licence asks to
  publish beside it (DOOM's source).
- `packages.json`: the maintainer's metadata, from which `index` is built.
- Packages over GitHub's 100 MB file limit (LibreOffice, MuseScore Studio and WebCore) are attached to
  [Releases](https://github.com/noah-kl/essentials/releases); the index
  gives their full URL.

okOS ships this repository's public key. It refuses an index that doesn't
verify, an index older than the one it already has, and any package whose
size or SHA-256 differs from the signed index. So these files can be
mirrored anywhere without being trusted.

The public key since 2 January 2027, for okOS 0.9.53 and newer, which move to
it by themselves:

```
047caeda0d823c5e7fc9e690fc2f35738bb1b94904ba34ed6f6e5eda2d3b8fcc8c41ece74165682303415c5f51e394f025f329c967cefa14df8ff1f149852aad61
```

## Maintaining

`tools/pkgrepo.py` in the okOS repository adds packages and re-signs the
index. The private key stays outside this repository:

```
python3 tools/pkgrepo.py ../essentials add build/x86_64/shell-ports/dash.okp \
    --version 0.5.12-1 --summary "..."
```

`doom.kpkg` is from an older okOS package format and is kept for reference.

## Licences

- dash: BSD licence.
- jq (MIT) includes decNumber (ICU) and Oniguruma (BSD-2-Clause).
  [Licence notices](packages/jq-1.8.2-2-notices.zip)
- curl (curl licence) includes Mbed TLS, zlib and the okOS CA bundle.
  [Licence notices](packages/curl-8.23.0-1-notices.zip)
- xz (0BSD and public domain).
  [Licence notices](packages/xz-5.8.5-1-notices.zip)
- zstd (BSD-3-Clause).
  [Licence notices](packages/zstd-1.6.0-1-notices.zip)
- bzip2 (BSD-style bzip2 licence).
  [Licence notices](packages/bzip2-1.0.8-1-notices.zip)
- lz4 (GPL-2.0-only CLI, BSD-2-Clause library).
  [Corresponding source](packages/lz4-1.11.1-2-source.tar.gz)
  and [licence notices](packages/lz4-1.11.1-1-notices.zip).
- bsdtar and bsdcpio (libarchive, BSD-2-Clause).
  [Licence notices](packages/libarchive-3.8.11-1-notices.zip)
- zip and unzip (Info-ZIP) are okOS builds with Debian maintenance patches.
  [zip notices](packages/zip-3.0-1-notices.zip) and [unzip notices](packages/unzip-6.0-1-notices.zip)
- bmake (BSD). [Licence notices](packages/bmake-20260912-1-notices.zip)
- byacc (public domain). [Notices](packages/byacc-20260126-1-notices.zip)
- m4 (BSD and ISC). [Licence notices](packages/m4-6.7-1-notices.zip)
- bc and dc (BSD-2-Clause). [Licence notices](packages/calculators-7.0.3-1-notices.zip)
- file (BSD) ships with its magic database. [Licence notices](packages/file-5.48-1-notices.zip)
- mandoc (ISC and BSD) includes zlib for gzip-compressed manuals.
  [Licence notices](packages/mandoc-1.14.6-1-notices.zip)
- qjs (QuickJS, MIT). [Licence notices](packages/qjs-2026-06-04-1-notices.zip)
- MicroPython (MIT). [Licence notices](packages/micropython-1.29.0-1-notices.zip)
- tree (GPL-2.0-or-later). [Corresponding source](packages/tree-2.3.2-2-source.tar.gz)
  and [licence notices](packages/tree-2.3.2-1-notices.zip).
- GNU make (GPL-3.0-or-later). [Corresponding source](packages/make-4.4.1-2-source.tar.gz)
- Git and its HTTP(S) helpers (Git GPL-2.0-only, libcurl curl licence, Mbed TLS
  GPL-2.0-or-later option, zlib licence, Mozilla CA data MPL-2.0).
  [Corresponding source](packages/git-2.56.1-3-source.tar.gz)
- CPython (Python licence) includes its standard library and zlib.
  [Licence notices and port changes](packages/python3-3.13.18-1-notices.zip)
- cmark (BSD). [Licence notices](packages/cmark-0.31.2-1-notices.zip)
- ed (OpenED, BSD and ISC). [Licence notices](packages/ed-7.4-1-notices.zip)
- b3sum uses the upstream BLAKE3 C library (CC0) with the okOS command (MIT).
  [Licence notices](packages/b3sum-1.8.7-1-notices.zip)
- toybox: 0BSD.
- Lua (MIT) provides the `lua` interpreter. Its
  [distribution archive](packages/lua-5.5.1-2-distribution.zip) includes the
  Lua and runtime licence notices.
- SQLite (public domain) provides the `sql` shell. Its
  [distribution archive](packages/sql-3.54.1-2-distribution.zip) includes the
  SQLite and runtime licence notices.
- The Lua and SQLite okOS adapters use the [okOS MIT licence](packages/okos-port-LICENSE.txt).
- LibreOffice: MPL-2.0 (some parts also LGPLv3+). The corresponding source
  is the upstream release plus the okOS patch and build files attached to
  [its release](https://github.com/noah-kl/essentials/releases/tag/libreoffice-26.8.3.1-2).
- VLC 3.0.24 (GPL-3.0-or-later), linked statically with Qt 6.12.1,
  FFmpeg (LGPL-2.1-or-later), and the libraries listed in the package.
  The [corresponding source](https://github.com/noah-kl/essentials/releases/download/vlc-3.0.24-1/vlc-3.0.24-1-source.zip)
  includes upstream sources, okOS patches, build scripts, and licence notices.
- WebCore, okOS's web browser, links WPE WebKit 2.54.4, GLib, glib-networking,
  libsoup, libtasn1, libgcrypt, libgpg-error, FFmpeg (all LGPL) and Hunspell
  (MPL-1.1/GPL/LGPL) statically, with other libraries under permissive licences.
  The licence texts are in a pack inside the package.
  [Source](https://github.com/noah-kl/essentials/releases/download/webcore-2.54.4-1/okos-webcore-2.54.4-1-source.tar.xz):
  the upstream archives of those libraries, the okOS changes and build scripts,
  and the object files and script to link the browser with a changed library.
- KeePassXC 2.8.0 (GPL-2.0 or GPL-3.0), linked statically with Qt 6.12.1 (used
  under the GPL-3.0), Botan (BSD-2-Clause), qrencode (LGPL-2.1), zlib and
  minizip (zlib licence). [Corresponding source](packages/KeePassXC-2.8.0-1-source.zip):
  the upstream archives, the okOS patch and build files, and licence notices.
- Nicotine+ 3.3.11 (GPL-3.0-or-later) with a window made for okOS, linked
  statically with CPython 3.13 (Python licence) and Qt 6.12.1 (used under the
  GPL-3.0). It includes DejaVu Sans (Bitstream Vera licence), Droid Sans
  Fallback (Apache-2.0) and Noto Emoji (SIL OFL 1.1).
  [Corresponding source](packages/nicotine-3.3.11-1-source.zip):
  the upstream archive, the okOS patch and build files, and licence notices.
- MuseScore Studio 4.7.8-1 (GPL-3.0-only), linked statically with Qt 6.12.1.
  The [corresponding source](https://github.com/noah-kl/essentials/releases/download/musescore-4.7.8-1/musescore-4.7.8-1-source.tar.gz)
  includes the upstream archives and the okOS patches and build tools.
- FeatherPad: GPL-3.0-or-later, linked statically with Qt 6.12.1 (used
  under the GPL-3.0) and hunspell 1.7.6 (MPL-1.1/GPL/LGPL), with the SCOWL
  en_US dictionary. [Corresponding source](packages/FeatherPad-1.6.4-3-source.zip) (earlier: [1.6.4-2](packages/FeatherPad-1.6.4-2-source.zip)):
  the upstream archives, the okOS patch and build files, and licence notices.
- bash 5.3 with official patches 1–20 (GPL-3.0-or-later), linked statically
  with ncurses 6.6 (MIT/X11). [Corresponding source](packages/bash-5.3.20-6-source.tar.gz) (earlier: [5.3.20-3](packages/bash-5.3.20-3-source.tar.gz), [5.3.20-2](packages/bash-5.3.20-2-source.tar.gz), [5.3.20-1](packages/bash-5.3.20-1-source.tar.gz)):
  the upstream archive, the patches, the okOS prompt patch and build script.
- less (GPL-3.0-or-later or the Less License), with ncurses.
  [Corresponding source](packages/less-710-4-source.tar.gz) (earlier: [710-1](packages/less-710-1-source.tar.gz))
- GNU nano (GPL-3.0-or-later), with ncurses.
  [Corresponding source](packages/nano-9.4-4-source.tar.gz) (earlier: [9.4-1](packages/nano-9.4-1-source.tar.gz))
- tput (ncurses, MIT/X11).
- oktools (part of okOS).
- okTerm (okOS, MIT) includes libvterm (MIT), stb_truetype (public domain or
  MIT), IBM Plex Mono and Noto Emoji (SIL OFL 1.1), DejaVu Sans Mono (Bitstream
  Vera and Arev licences) and Droid Sans Fallback (Apache-2.0). The licence texts are in a pack
  inside the package.
- okDirStat (okOS, MIT) includes stb_truetype (public domain or MIT) and Inter
  (SIL OFL 1.1). The licence texts are in a pack inside the package.
- bash, less, nano, tput and okTerm carry their licence texts in a pack
  inside the package as well.
- e1000, e1000e, igb and r8169: network drivers from Linux 6.18.70 with okOS's
  compatibility layer (GPL-2.0). `pkg` asks for an administrator's password
  to install one. r8169 has not been tested on its hardware. Corresponding
  source: [e1000](packages/e1000-6.18.70-2-source.tar.gz), [e1000e](packages/e1000e-6.18.70-2-source.tar.gz), [igb](packages/igb-6.18.70-2-source.tar.gz), [r8169](packages/r8169-6.18.70-2-source.tar.gz).
- iwlwifi: Linux 6.18.70's driver for Intel Wi-Fi adapters, 7000 series to
  AX211 (GPL-2.0). It has not been run on a real adapter yet.
  [Corresponding source](packages/iwlwifi-6.18.70-2-source.tar.gz)
- iwlwifi-firmware: Intel's firmware files for it, unmodified, from
  linux-firmware 20261124, under [Intel's licence](packages/iwlwifi-firmware-20261124-1-LICENCE.txt).
- mt7921e: Linux 6.18.70's driver for MediaTek's MT7921, MT7922 and MT7920
  Wi-Fi adapters (GPL-2.0). Works on an MT7921 with WPA2 networks.
  [Corresponding source](packages/mt7921e-6.18.70-2-source.tar.gz)
- mt7921e-firmware: MediaTek's firmware files for it, unmodified, from
  linux-firmware 20261124, under [MediaTek's licence](packages/mt7921e-firmware-20261124-1-LICENCE.txt).
- Luanti 5.18.1 (LGPL-2.1-or-later) with Minetest Game 5.8.0 (LGPL-2.1-or-later
  and MIT code, Creative Commons media), linked statically with SDL2, Mesa,
  LLVM, SQLite, zlib, zstd, libpng, libjpeg-turbo, FreeType and libzip. No sound
  yet. [Corresponding source](packages/luanti-5.18.1-2-source.zip): the upstream
  archives, the okOS changes and build script, and licence notices.
- Krita 6.0.4.1 is an experimental x86-64 port with a software canvas,
  basic painting tools, and KRA and PNG support. Licence notices are in
  the package. [Corresponding source](https://github.com/noah-kl/essentials/releases/download/krita-6.0.4.1-1/krita-6.0.4.1-1-source.zip).
- Scan Text (`ocr`) uses Tesseract 5.5.6 and tessdata_fast 4.1.0 to
  recognize English text in PNG, JPEG and TIFF images offline. It can copy
  the result or save it as a UTF-8 text file. Licence notices are in the
  package. [Build sources](https://github.com/noah-kl/essentials/releases/download/ocr-5.5.6-2/ocr-5.5.6-2-source.zip).
- Audacity 4.0.2 (GPL-3.0) edits, plays and exports audio files. It can't record
  yet. Linked statically with Qt 6.12.1, wxWidgets, the codecs FLAC,
  LAME, mpg123, Ogg, Opus, Vorbis, WavPack and TwoLAME, libsndfile, libid3tag, SoX
  Resampler, PortAudio, SQLite, FreeType and HarfBuzz. Licence notices are in the
  package. [Corresponding source](https://github.com/noah-kl/essentials/releases/download/audacity-4.0.2-1/audacity-4.0.2-1-source.zip).
- 7-Zip 26.07 (`7zz`, and the same program as `7z`): LGPL-2.1-or-later, with
  BSD and public domain parts. The RAR code is under the unRAR restriction: it
  may not be used to recreate the RAR compression algorithm. The licence texts
  are in the packages. [Corresponding source](packages/7zip-26.07-1-source.tar.gz):
  the upstream archive, the okOS patch and the build recipe.
- QEMU 11.2.0 (`qemu-system-x86_64` and `qemu-img`, GPL-2.0 with parts under
  other licences) runs BIOS guests in a window with software emulation. Guests
  have no network. Linked statically with GLib (LGPL-2.1-or-later), PCRE2,
  libffi, pixman, zlib and SDL2, with SeaBIOS (LGPL-3.0) as firmware. The licence
  texts are in the packages.
  [Corresponding source](https://github.com/noah-kl/essentials/releases/download/qemu-11.2.0-1/qemu-11.2.0-1-source.zip).
  Try it in Terminal, with the CD image in your home folder:

  ```
  launch qemu-img create -f qcow2 guest.qcow2 64M
  launch qemu-system-x86_64 -m 384 -nic none -display sdl -cdrom guest.iso -boot d -hda guest.qcow2
  ```

  Ctrl+Alt+G releases the mouse.
- okMusic (okOS, MIT) makes music on eight tracks with built-in instruments,
  records from the microphone, and exports WAV and MIDI files.
- Powered Chess includes the Cburnett piece set by Colin M. L. Burnett
  under the 3-clause BSD licence. The package includes the SVGs and licence.
- doom (doomgeneric): GPL-2.0-or-later. The corresponding source is
  `packages/doom-0.1-2-source.zip`. Game data (a WAD) is not included.
