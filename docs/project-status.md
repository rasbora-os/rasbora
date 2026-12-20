# Project Status

Where the Rasbora fork stands, for the next person or agent session that
picks up the work. Update it when a piece of work lands or a decision is
made.

Last updated: 2026-12-16.

## The fork

Rasbora is an independently maintained fork of
[Cutefish](https://github.com/cutefishos/cutefish). Every Cutefish component
repository is forked, as a GitHub fork, into the
[rasbora-os](https://github.com/rasbora-os) organization: 27 in all. A
repository whose name said Cutefish is renamed, `cutefish` to `rasbora` and
`cutefish-<name>` to `rasbora-<name>`, such as `rasbora-core` and
`xdg-desktop-portal-rasbora`; the rest keep their names. The two
organisation repositories, `cutefishos.github.io` (the website, which has
no licence) and `.github`, are not forked.

Each fork follows upstream: `origin` is `cutefishos/<repo>` and `fork` is
`rasbora-os/<repo>`. Only this repository is cloned from the fork as
`origin`. Checkouts keep the Cutefish names, such as `cutefish-core`,
because the build and packaging scripts look for them under those names.

### What is renamed, and what is not

Only what a user sees says Rasbora:

- the operating system name in `os-release` (`NAME`, `PRETTY_NAME`,
  `HOME_URL`, `BUG_REPORT_URL`)
- the logo, the About page in Settings, the installer, the boot splash and
  the fastfetch logo
- the session name in the login screen, systemd unit descriptions, polkit
  vendors, Debian package descriptions and `--help` texts
- the translated strings that named Cutefish, in every `.po` file, so the
  translations still match

Identifiers stay Cutefish, so merging upstream stays cheap: D-Bus names
(`org.cutefish.*`), Wayland protocols, binary and package names,
`XDG_CURRENT_DESKTOP=Cutefish`, the icon theme directory and
`os-release` `ID=cutefish`. Do not rename them unless that decision changes.

Every `LICENSE` file and Cutefish copyright line stays. Most components are
BSD-3-Clause; clause 3 forbids using the upstream author's name to promote
the fork, so the README says Rasbora is not affiliated with or endorsed by
Cutefish. The Open-Source Licenses page in Settings still credits Cutefish.

### Logo

A fish built from letters: the head is an "r", the body "as", and the two
tail lobes "bo" and "ra", so the whole fish reads "ras-bo-ra". Flat colours:
`#FFB547` head, `#FF8A4C` body, `#FF5E6C` tail, `#2A1B4D` eye. The source is
[images/rasbora-logo.svg](images/rasbora-logo.svg), the same file as
`settings/src/images/logo.svg` and `cutefish-installer/data/logo.svg`. The
boot splash `plymouth-theme/cutefish-logo/logo.png` is a 244×120 render of
it, and the fastfetch logo in `packaging` is generated from it in half-block
characters.

Below about 40 px the letters cannot be read. A head-only icon for small
sizes is still to be made.

### Merged into each fork's `main`

The rebrand commit, `feat(branding): rename the desktop to Rasbora`, is in
`main` of these 21 forks, fast-forwarded from branch `rebrand/rasbora`:
settings, cutefish-installer, cutefish-core, cutefish-compositor,
cutefish-framework, calculator, calendar, clock, disk-utility, preview,
system-monitor, terminal, text-editor, video-player,
xdg-desktop-portal-cutefish, cutefish-dm, cutefish-computer-use, icons,
plymouth-theme, packaging and this repository.

The other six forks are unchanged from upstream, because they show the user
no Cutefish name: filemanager, looks, qt-plugins, wallpapers,
cutefish-toolkit and cutefish-webkit.

## Quick Search

A Spotlight-like search on Meta+Space that finds applications, Settings
pages and the result of arithmetic. It is finished and reviewed but **not in
`main`**; the branches are pushed to the forks:

| Repository | Branch | Change |
|---|---|---|
| cutefish-compositor | `feat/quick-search` | The shell component in `src/shell/quicksearch`, and the Meta+Space accelerator |
| settings | `feat/list-pages` | `cutefish-settings --list-pages`, which the compositor reads the Settings pages from, and the shortcut row |
| cutefish | `docs/quick-search` | The architecture document names it |

Decisions:

- The search covers applications, Settings pages and a calculator. Search
  of files in Home comes later.
- The shortcut is Meta+Space under the PC convention and
  Control+Command+Space under the Command convention. Command+Space stays
  the applications' Control+Space, which switches input methods.
- Settings prints its own page list (`--list-pages`) rather than the
  compositor keeping a copy of it.

Open:

- It has not yet run in a real session, which [AGENTS.md](../AGENTS.md)
  requires before a GUI change is ready.
- Meta+Space takes the Super+Space key that fcitx5 and IBus use by default
  to switch input-method groups. Decide whether to keep it.
- The strings "Quick Search", "Calculator", "Application" and "Show Quick
  Search" are untranslated.

## Desktop Widgets

Widgets on the desktop, as on macOS: a clock, a calendar, battery levels, a
system monitor and photos, in small, medium and (for the monitor and photos)
large sizes. They sit on a grid over the desktop's icons and under every
window, are dragged to another cell at any time, and are added and removed
in an edit mode that "Edit Widgets…" opens, in the desktop's and each
widget's context menu. It is in `main` of cutefish-compositor (the `Widget`
window role and stacking layer, and `src/shell/widgets` with its
`org.cutefish.Widgets` service) and of filemanager (the desktop menu item).

Decisions:

- Each widget is a compositor window of its own role, in a stacking layer
  between the desktop and normal windows. It is never focused or activated,
  and shows on every desk.
- The layout is kept in the `widgets` preferences file, one group per
  widget with its kind, size, output and cell.
- The medium calendar shows the month beside the date instead of events:
  the shell has no calendar event source.
- The Photos widget shows a picture from the Pictures folder, or from a
  folder chosen in its context menu through the file manager's chooser,
  changing every 15 minutes. All Photos widgets share the folder.

Open:

- The Files desktop does not keep its icons out of the widgets' cells, so a
  widget may cover icons.
- The widget names and the gallery's strings are untranslated.

## Settings

Settings has no Storage page: Disk Utility covers disks and their space.
The page reached the settings fork's `main` and was reverted on 2026-12-16,
together with the disk size code it had moved to `src/common`.

## Automatic Brightness

The brightness service in cutefish-core sets the screen's brightness from
the ambient light sensor, read in lux through iio-sensor-proxy. It follows
Windows 11's default bucketed response: nine overlapping lux ranges at 10,
25, 40, 55, 70, 85 and 100%, and two outdoor buckets that Windows boosts
past 100% and Rasbora shows at full brightness. The brightness moves only
once the light leaves the current bucket's range, so it stays steady near a
boundary. A change the user makes while it runs moves every level by the
same offset, up to 50 points either way, and the offset is kept. Changes
fade over 1.5 seconds, and nothing is set while the display is dimmed for
idleness. The linux-surface kernel adds nothing here: the Surface Laptop 4's
sensor uses the stock `apds9960` driver.

## Building and testing

[building.md](building.md) applies, with these notes from building the
rebrand on Debian 13:

- Build in a folder on disk. On machines where `/tmp` is a tmpfs, a
  compositor build there fills memory. The compositor tests also run with a
  private `/tmp`, so sources kept under `/tmp` make the tests that read the
  source tree fail.
- The compositor and cutefish-dm build their tests only with
  `-DBUILD_TESTING=ON`. cutefish-core's session tests are a separate
  project in `session/tests`.
- cutefish-computer-use builds offline against Debian's `librust-*-dev`
  packages, as its `.cargo/config.toml` says.

These tests fail on unmodified upstream `main` too, so they are not
regressions:

| Repository | Tests | Why |
|---|---|---|
| clock | 38 `Languages/FitTest.EveryPageWithContent` | Environment, also on upstream |
| system-monitor | `UiTest.DetailsSize` | Also on upstream |
| video-player | `UiTest.EmptyWindow` | Also on upstream |
| terminal | `ShellTest` for zsh and fish | Need `/usr/bin/zsh` and `/usr/bin/fish` |
| cutefish-compositor | `scanout_test`, `viewporter_pixel_test`, `shadow_pixel_test`, `kept_blur_pixel_test`, `drm_output_test` | Depend on the GPU and DRM device |

## Still to do

- Decide whether Quick Search goes into `main`, after a real-session test.
- Rename the remaining documentation: `docs/architecture.md`,
  `docs/translating.md`, `docs/design-rules.md` and the component READMEs
  still say Cutefish, and the screenshots in `plymouth-theme` show the old
  logo.
- `packaging` still publishes to Cutefish's infrastructure: the ISO pulls
  from `download.cutefish.org`, `publish.sh` and `web/index.sh` name the
  Cutefish archive, and the live user and host are `cutefish`. Rasbora has
  no package archive, ISO or website yet.
- A head-only logo for icon sizes.
- File search in Quick Search.
