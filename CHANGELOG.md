# Changelog

Notable changes to Another Boring Piece. Versions follow
[semantic versioning](https://semver.org), and each one is published as a
[GitHub release](https://github.com/jopesh/omarchy-boringday/releases) from a
`v`-prefixed tag.

## [1.2.3] — 2026-12-05

### Security

- curl runs with `-q` and `--globoff` for the API and every image fetch. With
  `-q`, a `~/.curlrc` can no longer turn redirects back on behind the per-hop
  host check, or add a proxy or `insecure`. With `--globoff`, a URL with
  `[…]` or `{…}` in it is one transfer instead of many, so the hop count and
  timeout cover all of it.
- Cached thumbnails go through the same image check as a fresh download
  (type, dimensions and size) before the panel shows them. One that fails is
  deleted and fetched again, and the panel is only given thumbnails that
  passed. The palette preview checks the full image and the thumbnail the same
  way before aether reads either.

## [1.2.2] — 2026-12-04

### Security

- Images are fetched only from anotherboring.day's CDNs (`res.cloudinary.com`,
  `imagedelivery.net`) and `anotherboring.day` itself. A piece whose image URL
  names any other host, a non-default port or user info is dropped. Redirects
  are no longer left to curl: each hop is checked against the same host list
  before it is requested, with at most five hops inside the original timeout.
  This stops the API from pointing the plugin at arbitrary hosts, including
  addresses on the local network.

## [1.2.1] — 2026-12-02

### Fixed

- The panel reaches the theme's colors through a qualified
  `Commons.Color`, as the shell's own files do, so the plugin keeps resolving
  them on Omarchy 4.5 / 4.6 and Qt 6.12.

## [1.2.0] — 2026-11-19

### Added

- **Follow today's piece.** `"rotateTo": "today"` (or
  `omarchy-shell boringday rotateTo today`, or the stop after 24 hours on the
  panel's period cycle) keeps the wall on the daily release: shortly after
  midnight UTC the triple is fetched again and the new piece is set, and on
  startup the same happens if the latest release has not been set or checked
  yet. A piece set by hand after the release stays until the next one.
  Suggested by [@rgouveiamendes](https://github.com/rgouveiamendes) in
  [#7](https://github.com/jopesh/omarchy-boringday/issues/7).
- **Palette preview.** Highlighting **Build a theme from it** in the **More**
  menu shows six dots of the palette aether would build from the piece, in the
  configured extraction mode and light setting. It is read with aether's
  read-only `--extract-palette`, from the full image when it is cached and from
  the thumbnail otherwise.

### Changed

- **Themes default to aether's own reading.** `extractMode` now defaults to
  `normal`, where aether picks a monochrome or a chromatic palette from the
  image, instead of `pastel`. Set `"extractMode": "pastel"` to keep the old
  look; a mode already set in `shell.json` is unaffected.
- **A quieter panel.** The six icon buttons are gone. Under the preview,
  **Set as background** is the one button, and **More** (or `m`) holds saving
  a copy, adding to the current theme, building a theme and opening the art
  page. The list keeps a single **Shuffle**; fetching today's set again is
  still `r` and a middle-click on the bar pill.
- The rotation period is a dropdown — every hour, 3, 12 or 24 hours, or
  today's piece — on its own row under the switch. It stays usable while
  rotation is off, so the period can be picked first.
- The list marks the piece that is on the wall.

### Fixed

- `boringday today` sets today's piece even when the triple has not been
  fetched yet, or when the one held is from before midnight, instead of
  returning after starting a fetch.

## [1.1.1] — 2026-11-19

### Fixed

- At a fractional display scale (seen at 1.25) the first tag chip under the
  preview was drawn without its left border; the chip row is now inset by one
  border width so it is. Thanks to
  [@rgouveiamendes](https://github.com/rgouveiamendes) in
  [#5](https://github.com/jopesh/omarchy-boringday/pull/5).

## [1.1.0] — 2026-11-19

### Added

- **Build a theme from a piece.** `g`, the 󰸌 button, or
  `omarchy-shell boringday theme` hands the artwork to
  [aether](https://github.com/omacom-io/aether), which pulls sixteen colours
  out of it and retints Hyprland, waybar, mako, btop, the terminals and the
  editors, setting the piece as the wallpaper on the way through. Aether keeps
  one theme and rewrites it every time, so this is a switch rather than a
  collection; the theme that was current before it is untouched and still in
  `omarchy theme set`. Aether is optional — without it on `PATH` the action is
  drawn disabled and says so, and everything else works as before.
- Two settings for that build: `extractMode` (one of aether's palette modes,
  defaulting to `pastel`) and `lightMode` (build the light variant instead of
  the dark one). Both are validated against a list we control, and anything
  unrecognised falls back to `pastel` rather than failing the build.
- `←` / `→` now cycle the rotation period backwards and forwards while the
  cursor is on the rotation row.
- `boringday status` reports `extractMode`, `lightMode`, whether aether is
  present, and whether a theme build is in flight.

### Changed

- **Shuffle refills the list instead of setting a piece.** `s` and the 󰒟
  button now leave the wall alone: today's piece stays pinned at the top and
  the two rows behind it are replaced by two more drawn at random. Setting a
  random piece outright is still what `boringday random` and the rotation do.
- The 󰒟 and 󰑐 buttons moved onto the list's own header. The row under the
  preview acts on the piece being previewed; these act on the list.
- The bar pill says rotation with its glyph rather than its colour — 󰚰 while
  rotating, 󰋩 otherwise — so the bar keeps one colour. Right-click no longer
  shuffles.
- The rotation period is a value on the rotation row rather than four chips on
  a row of their own. A period set by hand in `shell.json` now reads as itself
  ("every 45 minutes") instead of leaving every chip unselected, and cycling
  from it lands on the nearest preset.

### Fixed

- A theme build, a background set and a scheduled rotation can no longer move
  the background symlink at the same time: a set queues behind a build and is
  applied when it exits, including when it fails, and a rotation beat that
  lands mid-build waits it out rather than being dropped.

## [1.0.0] — 2026-08-21

- First release. Today's piece plus two more in a bar pill, one click to set
  any of them, optional rotation on a schedule, `t` to keep a piece in the
  current theme, `d` to save a copy, and a `boringday` IPC target so all of it
  works with no bar widget on screen.

[1.2.3]: https://github.com/jopesh/omarchy-boringday/releases/tag/v1.2.3
[1.2.2]: https://github.com/jopesh/omarchy-boringday/releases/tag/v1.2.2
[1.2.1]: https://github.com/jopesh/omarchy-boringday/releases/tag/v1.2.1
[1.2.0]: https://github.com/jopesh/omarchy-boringday/releases/tag/v1.2.0
[1.1.1]: https://github.com/jopesh/omarchy-boringday/releases/tag/v1.1.1
[1.1.0]: https://github.com/jopesh/omarchy-boringday/releases/tag/v1.1.0
[1.0.0]: https://github.com/jopesh/omarchy-boringday/releases/tag/v1.0.0
