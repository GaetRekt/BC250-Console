# The console's screensaver

[Français](README.md) · **English**

<p align="center"><img src="../media/console-economiseur.jpg" alt="The screensaver: at the top, the darkened covers of the last games played; below, the emblem, the time in large type, an amber line and the date" width="720"></p>

An HTML page that Steam shows as its screensaver in Big Picture mode: a clock on a graphite ink ground, the emblem and a line in the console's amber and, above it, the darkened covers of the last four games played. It goes with the BC250 Nova theme but works without it.

- **Quiet**: one short animation, once a minute (the time changes, the clock moves slightly so the screen is not marked, the row of covers moves on by one game). Nothing runs between two minutes.
- **Waking up**: a button of the controller closes it. Steam does not answer to the directional pad; the ConsoleDeck plugin adds it when installed.
- **Offline**: Steam opens the screensaver in a view that can only reach its own folder. The page downloads nothing, neither font nor picture.
- **Language and clock**: the page follows Steam's language. In French, the time is written on 24 hours; in any other language, the page is in English and the time follows the region's custom (12-hour with AM/PM in the United States, 24-hour in the United Kingdom). Steam does not pass its "24-hour clock" setting on to the screensaver: to choose yourself, see [Language and clock format](#language-and-clock-format-optional).

## Installation

As the console's user (not as root):

1. Create the folder `~/.steam/root/config/uioverrides/screensavers/bc250/`.
2. Save the HTML block at the end of the [French page](README.md#la-page) in it as `index.html` (the page is the same for both languages). From the repository's folder, these two commands do it:

   ```sh
   A=~/.steam/root/config/uioverrides/screensavers/bc250; mkdir -p "$A"
   sed -n '/^```html$/,/^```$/p' screensaver/README.md | sed '1d;$d' > "$A/index.html"
   ```

3. In Steam's settings, choose "uioverride-bc250" as the screensaver.

If the folder was created as root by mistake, Steam reads it but you can no longer replace the page: `sudo chown -R "$USER": ~/.steam/root/config/uioverrides/screensavers`.

## Covers of the last games (optional)

The page reads the last games played from a `games` subfolder made of four links to Steam's files: dates of last play (`localconfig.vdf` for Steam games, `shortcuts.vdf` for games added outside Steam), covers chosen in Steam (`grid`) and cached covers (`librarycache`). Nothing is copied. The links are made once; the account used is the one that played last (make them again after changing accounts):

```sh
A=~/.steam/root/config/uioverrides/screensavers/bc250
U=$(ls -t ~/.steam/steam/userdata/*/config/localconfig.vdf | head -1); U=${U%/localconfig.vdf}
mkdir -p "$A/games"
ln -sfn ~/.steam/steam/appcache/librarycache "$A/games/librarycache"
ln -sfn "$U/grid" "$A/games/grid"
ln -sfn "$U/localconfig.vdf" "$A/games/localconfig.vdf"
ln -sfn "$U/shortcuts.vdf" "$A/games/shortcuts.vdf"
```

The page takes the last eight games that have a cover (the one chosen in Steam first, otherwise Steam's own; tools such as Proton are left out), when it starts and then every half hour, and shows four of them. A picture a plugin draws for want of art (dark gradient, console name at the top, title at the foot) is not taken for a cover. A game hidden in Steam's library (« Hide this game ») is never shown, as on NovaHome's home; the same game is shown only once. Without the `games` folder, or with no cover found: the clock alone.

To remove the covers but keep the clock: delete `~/.steam/root/config/uioverrides/screensavers/bc250/games` (they are only links).

## Language and clock format (optional)

With no setting, the page reads the language of the view Steam opens for it. To set a language or the clock format, save a `settings.json` file next to `index.html`:

```sh
A=~/.steam/root/config/uioverrides/screensavers/bc250
printf '{"language": "en", "h24": true}\n' > "$A/settings.json"
```

| Key | Values | Effect |
|---|---|---|
| `language` | `"fr"`, `"en"` or another language code | `fr`: the page in French; any other value: in English |
| `h24` | `true`, `false` | the time on 24 hours, or on 12 hours with AM/PM, whatever the language |
| `accent` | a colour `"#rrggbb"` | the emblem and the line under the time in that colour (by default the amber `#edb067`) |
| `ink` | a colour `"#rrggbb"` | the ground in that colour (by default the graphite ink `#0d0c0a`) |

Every key is optional; a colour not written `#rrggbb` is ignored. A console plugin may write the accent and ink of the chosen look there. The page reads this file again when it starts and then every half hour; a missing or unreadable file changes nothing. To go back to the default: delete `settings.json`.
