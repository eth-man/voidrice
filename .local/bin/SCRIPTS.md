# Directory of Scripts

All user-created scripts live in `~/.local/bin/`, sorted into sub-directories
for management only. Every sub-directory is added to `$PATH` wholesale by this
line in `~/.profile`, so any executable here is callable by bare name
regardless of which folder it sits in:

```
export PATH="$PATH:$(du "$HOME/.local/bin/" | cut -f2 | tr '\n' ':' | sed 's/:*$//')"
```

A new script therefore needs nothing but `chmod +x`. Conversely, a script that
is not executable is silently unreachable.

Scripts marked **(fork)** do not exist in Luke Smith's upstream voidrice.

## `statusbar/`

Status bar modules. The bar is ablocks, whose blocks are compiled in from
`~/ablocks/config.h`; `~/.config/i3blocks/config` lists the same blocks for
i3blocks, kept as a fallback. Modules handle clicks through `$BLOCK_BUTTON`,
colour themselves with pango `<span>`s in the theme's colours (`sb-theme`), and
draw their icons from the suckless icons font. A module registered on signal N
is refreshed on demand by `sigbar N`.

- `barnote` -- **(fork)** Notification headlines on the bar. dunst runs it for every notification (the `[barnote]` rule in `dunstrc`) and it records the headline; the bar runs it bare and shows it, leftmost, in the theme's text colour, or red when critical. Under ablocks the headline fades in (`notein`), stays as long as dunst's popup and fades out (`noteout`) as it closes; i3blocks just shows it for that long. Nothing shows while dunst is paused. Left click hides it at once. Signal 22.
- `battery` -- Power remaining, with the icon and colour tracking charge level. Takes the battery name as an argument (`battery BAT0`). Middle click hides or shows the percentage; hidden, it still shows while the battery is red and as the charger goes in or out. Below 10% while discharging it raises a critical dunst notification that stays on screen and is re-raised on the next 5s refresh if dismissed, and at 5% it suspends the machine after a 10s grace period which plugging in cancels. It will not suspend again for 5 minutes, so waking a still-critical machine does not drop straight back to sleep; connecting the charger re-arms it. Thresholds are the `warn_capacity` and `suspend_capacity` variables at the top of the low-battery section. Below 20% while discharging it dims the screen to 30% with `xbacklight`, once per discharge: turned back up, it stays up until the charger has been in. Its state lives in `~/.local/state/sb-battery/`. Under ablocks it also asks for the `lowbat` animation at or below `anim_capacity` (20%) while discharging: a red battery filling up, three times every 30s. Plugging the charger in plays a purple animation once: the battery fills and the bolt pulses; pulling it out fades the bolt away.
- `backlightupdate` -- **(fork)** Daemon that refreshes the `brightness` block (signal 13) whenever udev reports a backlight change, from the keys, a scroll or any other tool, so the new level shows at once. Started from `xprofile`, like `powerupdate`.
- `brightness` -- **(fork)** Backlight icon, shifting with brightness. Under ablocks the percentage shows beside it for 1.5s when the level changes, then fades; under i3blocks it always shows. Scroll to change (needs `xbacklight`). Signal 13, sent by `backlightupdate`.
- `clock` -- The date as a number plate ("OCT 19"), the weekday as its place in the week (a tall bar among seven ticks; the week starts on Monday unless `~/.local/share/weekstart` holds another day, 1-7; `showweek=0` at the top of the script hides it) and the time in seven-segment digits over their faint unlit segments, like the time circuits in Back to the Future; under ablocks the digits that change roll down like a flip clock. On 21 October, every year, the plate reads OUTATIME, and the right-click help explains why. Click for the month and upcoming calcurse events.
- `cpu` -- CPU temperature. Click for the most processor-intensive processes.
- `disk` -- Disk usage for the mountpoint given as an argument.
- `failed` -- **(fork)** Count of failed systemd units, system and user. Hidden entirely when nothing has failed, so it costs no bar width until it matters; a failed unit is otherwise invisible until you happen to run `systemctl`. Left click lists them. Signal 15.
- `help` -- A question mark that opens the readme when clicked.
- `i3-keyboard-layout` -- **(fork)** Current keyboard layout; cycled by `$mod+control+space`. Signal 30.
- `internet` -- **(fork, reworked)** Wifi and ethernet state. Icons grey out (`C_DIM`) when a link is down. The wifi icon lights one arc per quarter of signal, the rest faint beneath, with the percentage beside it; middle click hides or shows the percentage. Click for `nmtui`. Signal 20. Under ablocks the wifi icon animates on a change of state: red bars draining on a disconnect, repeated every 30s while offline, green bars filling once on a reconnect. Clicking it opens `nmtui` in the background and sweeps the bars as if scanning.
- `iplocate` -- Geolocation of the current public IP. Needs `geoiplookup`.
- `mailbox` -- Unread mail count, for use with mutt-wizard. Signal 12. Under ablocks the icon bounces when the unread count goes up.
- `memory` -- Memory usage. Click for the most memory-intensive processes.
- `mpdupdate` -- Daemon that refreshes the `music` block whenever mpd changes. Signal 11.
- `music` -- Current song; greyed and italic when paused.
- `nettraf` -- **(fork)** Network throughput in bytes per second since the last run. An arrow dims while its direction idles (under 1 KiB/s). Under ablocks, from 1 MiB/s (teal) or 10 MiB/s (amber) the fast arrow streams in its direction, then shows its rate for a moment, over and over until it drops under half that. Middle click hides or shows the rates; hidden, the block is just its two arrows and a fast rate briefly covers both, as a whole number (`2M`), in the same width. Complements `ping-lat` (latency) and `internet` (link state).
- `news` -- Unread newsboat articles. Opens newsboat or refreshes feeds. Signal 6.
- `pacpackages` -- **(fork, reworked)** Count of upgradable packages via `yay`. Only meaningful if a cronjob syncs repositories. Signal 8.
- `ping-lat` -- **(fork)** Network latency monitor. Colours by threshold and raises a dunst notification above 80ms/110ms. Signal 18.
- `popupgrade` -- Spawns a `yay` upgrade, then refreshes `pacpackages`.
- `gitcheck` -- **(fork)** State of this dotfiles repository: a tick when clean and level with origin, a down arrow and count when updates are waiting to pull, an up arrow when commits are unpushed, a warning sign when there are uncommitted changes. Fetches at most once every 15 minutes and runs with `GIT_TERMINAL_PROMPT=0` so it can never block the bar on a credential prompt. Signal 14.
- `sb-theme` -- **(fork)** Not a module: sources the desktop's palette, `~/.config/theme/palette` (`C_NORM`, `C_DIM`, `C_OK`, `C_INFO`, `C_WARN`, `C_ALERT`, `C_ACCENT`, ...), and adds an `sb()` helper, so every module colours by name and the whole bar is recoloured from one file.
- `sb-bluetooth` -- **(fork)** Bluetooth state. Distinguishes off, blocked by rfkill, scanning, and connected; when a device is connected it shows an icon matching the device class (headset, phone, mouse, keyboard) plus that device's own battery when it reports one, marked below 20%. Left click opens `dmenu-bluetooth`, middle click toggles adapter power (clearing an rfkill block first). Signal 17.
- `sb-price` -- **(fork)** Cryptocurrency ticker. Signal 29.
- `screen-timeout` -- **(fork)** Toggles and displays the screen timeout: the screen blanks and locks after it, 5 minutes from login. Its menu also switches `stillwatching` off and on.
- `spotifyControls`, `spotifyPlay` -- **(fork)** Spotify transport controls and now-playing. Signal 19.
- `tasks` -- **(fork)** Outstanding background jobs queued with task spooler by `qndl`/`queueandnotify`, shown as total(queued). Hidden when the queue is empty. Signal 16.
- `powerupdate` -- **(fork)** Daemon that refreshes the `battery` block (signal 21) whenever udev reports a power_supply change, so plugging the charger in shows at once, with the purple plug-in animation under ablocks. Started from `xprofile`, like `vpnupdate`.
- `torrent` -- Torrents idle, downloading or seeding. Signal 7.
- `volume` -- The speaker, with no waves at 0% and one, two or three by thirds; grey and crossed when muted. Under ablocks the percentage shows only for a moment when the volume changes, sliding up or down with it (amber, the speaker shaking, at 100% and over), and the waves drain on a mute and fill on an unmute; i3blocks always shows it. Middle click mutes, scroll changes. Signal 10.
- `vpn` -- **(fork)** VPN state for both WireGuard and OpenVPN, naming the active tunnel. Left click hands off to `wg-toggle`; middle click shows endpoint, handshake age and transfer counters. Signal 3. Under ablocks the icon bounces when a tunnel comes up and blinks when it drops.
- `vpnupdate` -- **(fork)** Daemon that refreshes the `vpn` block whenever a network interface appears or disappears, so a tunnel raised by hand with `wg-quick` updates the bar as fast as one raised by `wg-toggle`. Started from `xprofile`. Signal 3. Also refreshes `internet` (signal 20), so wifi changes show within a second.
- `weather` -- **(fork, reworked)** Forecast from wttr.in, with the temperature colour-coded by threshold. Signal 5.

## `cron/`

Cronjob scripts. None are enabled by default; see `IMPORTANT_NOTE.md` for the
environment exports a cronjob needs before it can raise notifications.

- `bgcron` -- **(fork)** Rotates the desktop wallpaper from `~/Wallpapers`.
- `checkup` -- Syncs package repositories and downloads (but does not install) updates.
- `crontog` -- Not a cronjob itself; toggles all user cronjobs on and off.
- `newsup` -- Refreshes newsboat feeds and updates the `news` block.

## `tools/`

Run manually or bound from within vim and other programs.

- `compiler` -- Compiles markdown, R markdown or LaTeX with the right command; runs `make && sudo make install` in a suckless source directory. Bound to `<leader>c` in vim.
- `dmenuhandler` -- Given a url, offers dmenu options for opening it. Used by newsboat as a link handler.
- `dmenupass` -- The `$SUDO_ASKPASS` password prompt.
- `ext` -- **(fork)** Extraction with options: `-c` extracts into the current directory rather than a new one.
- `extract` -- Detects an archive's type and runs the matching extraction command.
- `getbib` -- Finds a PDF's DOI via crossref.org and returns its bibtex entry.
- `getkeys` -- Prints the keybinding cheat sheets in `~/.config/getkeys/`.
- `ifinstalled` -- Checks that every named command exists, notifying and returning non-zero if any is missing. Used for optional dependencies: `ifinstalled ffmpeg sox || exit 1`.
- `linkhandler` -- Opens video urls in mpv, images in feh, music with wget, everything else in the browser.
- `lmc` -- Music/audio controller wrapping mpc and the mixer. The single place to change if you switch audio systems.
- `opout` -- "Open output": opens the PDF matching a `.md`/`.tex`/`.rmd`, or an `.html` in the browser. Bound to `<leader>p` in vim.
- `pauseallmpv` -- Pauses every running mpv instance over its IPC socket. Handles both socket layouts in use here: the `mpvSockets.lua` module's `/tmp/mpvSockets/<ppid>` and the older `/tmp/mpvsoc*` from the `mpv` alias in `aliasrc`.
- `ports` -- **(fork)** What is listening on this machine and what owns it, as a table of port/protocol/scope/process. `ports 8080` filters to a port; `ports -d` (`Mod+Ctrl+p`) picks one in dmenu to inspect, copy or kill. Sockets owned by other users need root to show a process and are marked rather than left blank.
- `podentr` -- Watches the newsboat queue with `entr` and runs `queueandnotify` on change.
- `qndl` -- Queues a download with taskspooler and notifies on completion.
- `queueandnotify` -- Reads the newsboat queue and hands each url to `qndl`. Replaces podboat.
- `remaps` -- Maps capslock to escape when tapped and super when held, and the menu key to super.
- `dotsync` -- **(fork)** Moves tracked files between `$HOME` and the repository at `~/voidrice-repo`, since `$HOME` is deliberately not a git work tree. `status`, `diff`, `capture` (into the repo), `deploy` (out to `$HOME`); the last two are a dry run until `-y`. The file list is always `git ls-files`, so only tracked paths move and an untracked private file cannot enter the repo.
- `voidrice-doctor` -- **(fork)** Self-check for the whole setup, bound to `Mod+Shift+F1`. Catches the failures that are otherwise silent: a script missing its executable bit is simply unreachable, a module that errors just shows an empty block, a glyph the Nerd Font lacks is quietly drawn by a substitute font, and a binding to an uninstalled command fails only when the key is pressed. Also flags bash-only syntax under a `sh` shebang, duplicate i3blocks entries, signal collisions, generated colour files out of step with the palette, and hex colours in i3, dunst or a bar module that bypass it. Exits with the number of failures.
- `remapd` -- **(fork, new)** Runs `remaps` again whenever a USB input device is hotplugged, so docking or attaching a keyboard does not silently lose the remap. Started from `xprofile`.
- `retheme` -- **(fork)** Desktop themes. Each theme is a file of colours in `~/.config/theme/` (`nord`, the default, `gruvbox`, `catppuccin`, `dracula`, `tokyonight`, `everforest`, `rosepine`, `space`), and `palette` there links to the one in use. `retheme NAME` switches the whole desktop, `retheme -m` picks one from dmenu, `retheme -w NAME` sets the theme's wallpaper too (from `~/.config/theme/wallpapers/NAME.*`, through `setbg`; without `-w` the wallpaper is left alone), `retheme -l` lists them, `retheme -t NAME` gives the terminal a theme of its own (`-t off` leaves it out with st's own colours, `-t same` has it follow the desktop again; the choice is the `terminal` link beside `palette`), and a bare `retheme` re-applies the one in use. Applying it writes `~/.config/x11/colors` (st, dmenu, and i3's borders and bar through `set_from_resource`) `~/.config/dunst/dunstrc.d/palette.conf` and GTK's `gtk.css` (3 and 4, over the `adw-gtk3-dark` theme, for Chrome's dialogs and the like) and zathura's `palette`, which `zathurarc` includes, then reloads X resources, i3, dunst, the bar and open terminals (by `SIGUSR1`, which st rereads its colours on). `-d DIR` works under another tree, such as the repo, without reloading; `-c` only checks the files are in step. Run by vim when the palette is saved.
- `rotdir` -- "Rotates" a directory listing around a chosen file so the image viewer can page through the rest of the directory in order.
- `rssadd` -- Appends a feed url to `~/.config/newsboat/urls`, refusing duplicates.
- `rssget` -- **(fork, new)** Discovers a site's RSS/Atom feed and passes it to `rssadd`. Knows the hidden feed urls for YouTube, Reddit, GitHub, GitLab and Medium; otherwise scrapes the page's `<link>` tags. Reads the clipboard when given no argument.
- `sac` -- **(fork)** SSH alias creator. `sac <alias> [<user>@]<hostname> [-p <port>]` appends a Host block to `~/.ssh/config`.
- `setbg` -- Sets the wallpaper, storing it at `~/.config/wall.png`.
- `shortcuts` -- Regenerates the shell, ranger and vifm shortcut files from `~/.config/bmdirs` and `~/.config/bmfiles`. Run automatically by vim when those files are saved.
- `sigbar` -- **(fork)** Refreshes status bar blocks: `sigbar N` re-runs the blocks registered on signal N, a bare `sigbar` re-runs them all. Signals i3blocks and ablocks alike, so callers keep working across a bar switch. Every refresh in this repo goes through it rather than `pkill -RTMIN+N i3blocks`.
- `texclear` -- Removes LaTeX build files. Run by vim on leaving a `.tex` file.
- `transadd` -- Handles torrent magnet links, starting `transmission-daemon` if needed.
- `vifmimg`, `vu` -- **(fork)** Ueberzug image previews for vifm.

## `i3cmds/`

Bound to keys in `~/.config/i3/config`; mostly dmenu interfaces.

- `cabl` -- **(fork)** The clipboard "plumber", `$mod+c`. Inspects the X selection, defines a shell function for each applicable handler, and offers them in dmenu. Because the menu is built from `declare -F`, adding a handler means adding a guarded `has 'regex' && name() { script "$1" ;}` line and the function name is what the user sees. Relative paths resolve against the focused terminal's shell.
- `camtoggle` -- Starts or kills the webcam preview.
- `ddspawn` -- Creates, shows and hides the dropdown terminal (`$mod+u`) and calculator (`$mod+a`).
- `displayselect` -- Choose which displays to use. `$mod+F3`.
- `dmenu-bluetooth` -- **(fork)** Bluetooth in one dmenu menu, each line saying what picking it does: `disconnect` a connected device, `connect` a paired one, `pair` one found by a scan (pairs, trusts and connects), `scan for new devices` (10 seconds, then the menu reopens), `forget a device`, and power. Devices are matched by exact name and acted on by address. Ends every action with a notification and `sigbar 17`.
- `dmenu-markdown` -- **(fork)** Opens any markdown file under `~/Documents` in the editor.
- `dmenu-screenlayout` -- **(fork)** Applies a saved `~/.screenlayout` profile. `$mod+Shift+F3`.
- `dmenumount` / `dmenuumount` -- The original mount helpers. Superseded by `mounter`/`unmounter` but kept and still callable by name.
- `dmenumountcifs` -- **(fork, new)** Discovers SMB servers on the LAN with avahi and mounts a share under `/mnt`. `$mod+Shift+F9`. Needs `avahi`, `smbclient`, `cifs-utils`.
- `dmenurecord` -- Audio, video or screencast recording. End with `killrecording`.
- `dmenuunicode` -- Searchable emoji picker; copies the character to the clipboard.
- `dropdowncalc` -- The dropdown calculator behind `$mod+a`.
- `ducksearch` -- DuckDuckGo search prompt, bangtags included.
- `hover` -- Floats the focused window into a bottom corner at a third of screen size.
- `i3resize`, `winresize` -- Window resizing, mapped to `$mod+Y/U/I/O`.
- `killrecording` -- Ends a recording cleanly. `$mod+Delete`.
- `lockscreen` -- **(fork, new)** Screen locker behind `$mod+x`, which xss-lock (started in xprofile) also runs when the screen saver starts and before sleep, holding the sleep back a second until slock covers the screen. Pauses mpd and every mpv instance, mutes, switches to a `us` layout for the password, runs `slock`, then restores the previous layout and mute state. Replaces an inline `xset ... && mpc pause && pauseallmpv && slock` chain in the i3 config, which left the screen unlocked whenever `mpc pause` failed.
- `maconv` -- **(fork)** Converts a MAC address between Cisco, Windows and Unix notation. Reached through `cabl`.
- `maimpick` -- Screenshot picker: area, window or full screen, to file or clipboard.
- `mounter` -- **(fork, new)** Mounts USB drives, LUKS volumes and Android phones. `$mod+F9`. Supersedes `dmenumount`, which could not handle encrypted drives; also tries a bare `mount` first so fstab entries just work.
- `mpv-hover` -- **(fork)** Plays a copied video url in a floating, sticky mpv window in the bottom right corner, at up to 720p; a second url joins the queue of the running mpv. Reached through `cabl`.
- `openvpn` -- **(fork)** Picks a `.ovpn` profile from `~/.local/ovpn-config` and connects.
- `oui-lookup` -- **(fork)** Looks up a MAC address vendor in the Wireshark `manuf` database, cached at `~/.local/share/manuf` and refreshed monthly. Reached through `cabl`.
- `prompt` -- Yes/No confirmation prompt used by the destructive bindings. Drawn in the palette, with the alert red for the selection.
- `samedir` -- Opens a terminal in the focused window's directory. `Mod+Shift+Return`. Walks the process tree outward and takes the first process with a usable cwd; the previous version took whichever process sorted last in `pstree`, which landed in `$HOME` whenever the shell had a child running.
- `showclip` -- Shows the clipboard and primary selection as notifications.
- `sshmenu` -- **(fork)** Picks a host from `~/.ssh/config` and connects. `$mod+Ctrl+s`.
- `stillwatching` -- **(fork, new)** Locks a laptop left playing a video, which holds the screen saver off: after 30 minutes without a key, click or mouse move (or the screen timeout, if longer), it asks, and runs `lockscreen` 30 seconds later unless touched. Off with the timeout's "Never" or the switch in the `screen-timeout` menu. Started from `xprofile`.
- `sysact` -- **(fork, new)** Session and power menu: lock, leave/restart i3, sleep, hibernate, reboot, shutdown, display off. `$mod+BackSpace`.
- `td-toggle` -- Starts or stops `transmission-daemon`. `$mod+F7`.
- `tmuxdd` -- Startup script for the dropdown terminal.
- `toggletouchpad` -- Turns the touchpad off and on through `xinput`, which works with libinput; `on` or `off` sets it, for the dedicated keys. Leaves a TrackPoint alone. Needs `xorg-xinput`.
- `torwrap` -- Opens the transmission TUI, starting the daemon if needed.
- `tutorialvids` -- Menu of tutorial videos. `$mod+Shift+e`.
- `unmounter` -- **(fork, new)** Unmounts drives and phones, and re-locks LUKS volumes afterwards. `$mod+F10`. Supersedes `dmenuumount`.
