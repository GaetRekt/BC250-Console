<p align="center"><img src="../assets/logo.svg" alt="Logo: an open book under an amber star, on a graphite ink tile" width="112"></p>

<h1 align="center">BC250 Nova</h1>

<p align="center">A living-room console theme for Steam's Big Picture mode, installed with CSS Loader.</p>

<p align="center"><a href="../README.md">Français</a> · <b>English</b></p>

<!-- ai-notice -->
> [!IMPORTANT]
> **Made with AI, as a draft.** The code and documentation in this repository were written with the help of artificial intelligence. This is not a finished product: it is here to suggest ideas and to show what is possible. Try it, borrow from it, build on it; it comes with no warranty and no promise of support.

---

BC250 Nova dresses the whole of Steam's Big Picture mode (Game Mode): a graphite ink, one hue per place for whatever has the focus (one colour per screen, no glow), text you can read from the sofa, and nothing that moves for no reason. It was designed and checked on a home-made living-room console built around an AMD BC250 board running CachyOS; it suits any Linux device that runs Steam in Big Picture mode with Decky Loader.

The theme is CSS only: it runs no program, stores nothing and connects to nothing.

## Contents

- [Preview](#preview)
- [Features](#features)
- [Compatibility](#compatibility)
- [Installation](#installation)
- [Options](#options)
- [With the other plugins](#with-the-other-plugins)
- [Performance](#performance)
- [Privacy](#privacy)
- [Troubleshooting](#troubleshooting)
- [Screensaver](#screensaver)
- [Repository layout and build](#repository-layout-and-build)
- [Credits](#credits)
- [License](#license)

Most screenshots show Steam in French (marked « French interface »); the theme works the same in every language.

## Preview

| | |
|---|---|
| ![Steam library, Favourites tab: covers with rounded corners, the first one ringed in ink, then chalk, the chosen tab as an amber pill, bottom legend with the controller's coloured glyphs](../media/bibliotheque.jpg) | ![Steam menu open over the home: graphite ink panel, the Home entry filled with amber; then Library, the doors to games together (Découvrir (Discover) first, Catalogue, Consoles, Magasin Steam (Steam Store), Boutiques (Stores) with its shop-front icon), Salons, Vidéos et directs (Videos & live), Amis (Friends), Steamcord, Captures, Téléchargements (Downloads), Paramètres (Settings), Marche/arrêt (Power); the screen behind under a dark veil](../media/menu-steam.jpg) |
| **Library** (French interface) | **Steam menu** (French interface) |
| ![Quick access menu on Quick Settings: icon rail, the chosen tab in amber, slider and toggle in amber on ink](../media/acces-rapide.jpg) | ![Steam's downloads: free space in large type, scheduled updates, the focused row lighter with its button in amber](../media/telechargements.jpg) |
| **Quick access menu** (French interface) | **Downloads** |

In the Steam menu above, Découvrir (Discover), Catalogue, Consoles, Boutiques (Stores), Salons (Rooms), Vidéos et directs (Videos & live) and Steamcord come from plugins, not from the theme; Boutiques is SkullKey, with the option that gives it that name.

**Steam's Settings**, in the « Console » form (default option): a column of sections titled « Steam's advanced settings », redrawn icons, larger text, the focused row filled with the accent.

| | |
|---|---|
| ![Steam's Settings, Display page: the column of sections, the Resolution row filled with chalk (the Settings place) and its list inverted](../media/reglages-affichage.jpg) | ![Steam's Settings, Notifications page: headers in sentence case, the focused row filled with chalk, its toggle ringed in ink](../media/reglages-notifications.jpg) |
| **Display** (French interface) | **Notifications** (French interface) |
| ![Steam's Settings, Storage page: the focused drive filled with chalk, the usage bar in light shades with its legend](../media/reglages-stockage.jpg) | ![Steam's Settings, System page: the language choice filled with chalk, update channels, the « 24-hour clock » toggle](../media/reglages-systeme.jpg) |
| **Storage** (French interface) | **System** |

**Notifications**: a bubble as wide as its text, top centre by default; position, size and style can be changed (see the [options](#options)).

**Bottom legend**: 16 px, sentence case, glyphs in the colours of the plugged-in controller (visible under the library above).

## Features

**One consistent look**

- A barely warm graphite ink everywhere, instead of Steam's black and gradients (the library, a game's page, downloads, search, lock screen and pages' backgrounds included).
- **Palettes to choose from** (« Palette » option): **Escales** (Waypoints) by default, one hue per place (amber at home and in the library, Rigel blue in the stores, brick in videos, lichen with friends, heather in the consoles, chalk in the settings); **Veillée** (Lamplight: one amber lamp on a brown ink), **Craie** (Chalk: the focus always chalk), **Ardoise** (Slate: one cool greyed hue) and **Menthe 2026** (Mint 2026: the theme's former colour). On a screen, one colour only, kept for whatever has the focus: tiles, buttons, menu rows, toggles, sliders.
- No glow or halo: a double focus ring (ink, then chalk) around pictures, an accent fill on a list row; you always see where the A button acts.
- Every contrast measured: text on the ink at least 7:1, text on the accent at least 7:1, in every palette.
- Fira Sans when it is installed on the system, otherwise Steam's own font.

**Readable from the sofa**

- Text of 16 px at least on full-screen pages (15 px for a friend's status), 15 px in the quick access menu, never capitals forced by the style.
- A 16 px bottom legend on a 48 px bar, 28 px glyphs in the controller's colours.
- Long titles and texts wrap instead of being cut.

**The whole interface**

- **One name per place** in the Steam menu: « Steam Store » for Steam's store, « Captures » for its screenshots — the same words as the NovaHome home screen. In French: « Magasin Steam », « Captures ». In any other language, Steam keeps its own words. SkullKey keeps its name and its icon, unless the « SkullKey sous le nom « Boutiques » » option is on.
- A game's page is measured on the page itself: the Play/Install bar stays visible when a plugin shows a panel above it. “Last played” and “Play time” read on any artwork, even a white one.
- Steam menu, quick access menu (Steam's tabs, Decky's list and plugin panels), library, game page, downloads, achievements, dialogs, context menus, on-screen keyboard, friends and chat, store and community.
- **Steam's Settings** in a console form: a column of sections titled « Steam's advanced settings », with redrawn icons, 32 and 22 px titles, 18 px rows, 16 px help text, the focused row filled with the accent and its control inverted. A look closer to Steam's stays available (« Classique » option).
- Notifications from Steam, Decky and Achievement Customizer, with adjustable position, size and style.
- Fixes for common plugins: SkullKey (page and panel), Non-Steam Badges, Proton Pulse, HowLongToBeat, DeckyHub.

**Replaces several themes**

BC250 Nova takes over, rewritten with its own values, what Round, Transparency Shadows & More, Top Bar Padding, Centered Game Text, Separator Eradicator, Console Notification, Custom Settings Page, Colored Toggles, Gradient Keyboard, Better Blur, Focus Highlight Color and Button Styled QAM bring. Those themes can be turned off; if they stay on, they no longer change anything.

## Compatibility

| Component | Version |
|---|---|
| Steam | client of 20 December 2026 (version 1797451042) or newer, in Big Picture mode; checked with version 1797911173 |
| Decky Loader | 4.0 (checked with 4.0.0) |
| CSS Loader | 2.1 (checked with 2.1.3) |
| System | Linux with Steam in Big Picture mode (checked on CachyOS); a 1080p screen is recommended |

The theme writes each Steam class in its newest form, which CSS Loader translates from one Steam update to the next with DeckThemes' translation table. Steam clients older than 20 December 2026 are no longer supported since version 2.18 of the theme.

## Installation

1. Install **Decky Loader**, then **CSS Loader** from Decky's store.
2. Get the theme, either:
   - the archive of the [latest release](https://github.com/GaetRekt/BC250-Console/releases), unpacked;
   - or the repository: `git clone https://github.com/GaetRekt/BC250-Console.git`.
3. Copy the `themes/BC250 Nova` folder into `~/homebrew/themes/`:

   ```sh
   mkdir -p ~/homebrew/themes
   cp -r "BC250-Console/themes/BC250 Nova" ~/homebrew/themes/
   ```

   With the archive, replace `BC250-Console` with the name of the unpacked folder: `BC250-Console-v` followed by the version number.
4. Open the quick access menu, Decky tab, then CSS Loader: reload the list of themes if needed, and turn **BC250 Nova** on.

**Update**: do the copy of step 3 again with the new version, over `~/homebrew/themes/BC250 Nova` and without deleting that folder, then reload the themes in CSS Loader. CSS Loader keeps in it, in `config_USER.json`, the options you chose and the fact that the theme is on: deleting the folder would erase them. What changed in each version is in the [changelog](../CHANGELOG.en.md).

**Uninstall**: turn the theme off in CSS Loader, then delete `~/homebrew/themes/BC250 Nova`. Steam gets its original look back at once.

## Options

The options are set in CSS Loader, under BC250 Nova. Their names are in French; the table gives their meaning.

<p align="center"><img src="../media/console-interface.svg" alt="The five palettes, each on its own ink, its name in a fill of its accent and, under it, the hue of each place: Escales (Waypoints, the default, with the focus ring, six hues), Veillée (Lamplight), Craie (Chalk, six marks), Ardoise (Slate) and Menthe 2026 (Mint 2026)" width="800"></p>

| Option | Values | Default |
|---|---|---|
| Palette | Escales (Waypoints), Veillée (Lamplight), Craie (Chalk), Ardoise (Slate), Menthe 2026 (Mint 2026) | Escales |
| Position des notifications | top left, centre or right; bottom left, centre or right | Haut au centre (top centre) |
| Taille des notifications (size) | Compacte, Normale, Grande (large) | Grande |
| Style des notifications | Encre (ink), Verre sans flou (glass without blur: the page or the game shows a little through), Accent (a 2 px edge in the accent), Sobre (plain, without logos or avatars) | Encre |
| Pictogrammes (glyphs) | Steam (those of the connected controller), PlayStation | Steam |
| Masquer Wi-Fi, Bluetooth et mode avion (hide Wi-Fi, Bluetooth and airplane mode) | Yes, No | No |
| SkullKey sous le nom « Boutiques » (SkullKey named « Stores ») | Yes (its entry in the Steam menu and its page are called « Stores », « Boutiques » in French, with a shop front icon), No | No |
| Menu translucide (translucent menu) | Yes (the game shows through the quick access menu, a light blur behind Steam's menus), No | No |
| Réglages de Steam (Steam's Settings) | Console (the form of our pages), Classique (the theme's colours only) | Console |

Without a plugin, Steam's pages take the home hue of the chosen palette. The « Personnalisée » (Custom) palette, a hue and an intensity chosen with the controller, and each place's own hue are set in the **Appearance** section of the console's plugins (see below): CSS Loader only offers lists.

« Masquer Wi-Fi, Bluetooth et mode avion » is for machines that only have an Ethernet port. Up to version 3.0.9 of the theme it was on by default: an older installation keeps its setting.

<p align="center"><img src="../media/nova-menu-translucide.jpg" alt="« Menu translucide » option: the quick access menu in ink at 82 %, the library shows through under a light blur; the panel's head stays solid" width="560"><br>« Menu translucide » option</p>

## With the other plugins

BC250 Nova works on its own. It also sets CSS variables (`--cx-accent`, `--cx-ink`, `--cx-place`, `--cx-radius`…) that Decky plugins can read to take the same look, and it follows `--cx-text-scale`, `--cx-motion` and `--cx-density` when a plugin sets them.

The console's plugins share one table of palettes with the theme and one **Appearance** section (palette, each place's hue, ink, text size, reduced motion, density), which sets the whole console or a single plugin. When one of them is installed, the look chosen in that section wins over the theme's « Palette » option, and each page takes its place's hue:

| With | What changes | Without it |
|---|---|---|
| [ConsoleDeck](https://github.com/GaetRekt/ConsoleDeck) | The « Settings » place. Its Appearance page also sets the theme's notifications, glyphs, and Wi-Fi and Bluetooth icons. It gives the screensaver the console's language, clock format and colours. | The options are set in CSS Loader; the screensaver keeps its own values |
| [NovaHome](https://github.com/GaetRekt/NovaHome) | The places of the home, Discover and friends | Steam's pages keep the home hue |
| [MediaDeck](https://github.com/GaetRekt/MediaDeck) | The place of videos and live | Nothing changes elsewhere |
| [GameDeck](https://github.com/GaetRekt/GameDeck) | The place of the stores | Nothing changes elsewhere |
| [ROMDeck](https://github.com/GaetRekt/ROMDeck), [DeckLink](https://github.com/GaetRekt/DeckLink), [SplitDeck](https://github.com/GaetRekt/SplitDeck) | Their pages take the colours set by the theme or by the plugins above | Nothing changes elsewhere |

Without the theme, each of these plugins keeps its own colours.

The theme reads these colours on the page itself: the Steam elements it dresses inside a plugin's page (tabs, buttons, settings rows) take that page's hue, even when it differs from the screen around it (a GameDeck panel in the quick access menu, a plugin set on its own). A screen thus has one hue only.

Other authors' plugins keep their own look, apart from the fixes listed under [features](#features). The theme sets no global rule that would change a plugin's layout.

## Performance

- Motion is limited to transforms and opacity, which the graphics card composes without repainting the page, except the focus ring's appearance (160 ms); no animation runs at rest.
- No blur, except with the « Menu translucide » option (8 px, only behind Steam's menus, never over a game).
- No costly `:has()` selector: switching tabs in the quick access menu takes one frame of 67 ms at most, as without the theme; the column of Steam's Settings follows the focus in 100 ms at most.
- In game, the theme costs nothing while Steam's menus are closed.

## Privacy

- **What is stored**: nothing by the theme. CSS Loader keeps, in its own settings, whether the theme is on and the options you chose.
- **What goes over the network**: nothing. The theme loads no remote font or picture; the only pictures it uses are the controller glyphs shipped with Steam. CSS Loader, on its side, downloads the translation table of Steam's classes from DeckThemes, as for any theme.
- The theme hides or changes no friend's name, avatar or picture: it only changes frames, colours and the focus.

## Troubleshooting

**The theme does not show in CSS Loader.** Check that the file `~/homebrew/themes/BC250 Nova/theme.json` exists (not `~/homebrew/themes/BC250 Nova/BC250 Nova/theme.json`) and belongs to your user, then reload the themes in CSS Loader or restart Decky.

**Wi-Fi or Bluetooth disappeared from the quick access menu.** The option was on by default up to version 3.0.9 of the theme, and an update keeps the settings. Set the « Masquer Wi-Fi, Bluetooth et mode avion » option to « No ».

**After a Steam update, a page lost its style.** Restart Decky: CSS Loader then reloads its translation table. If Steam's Settings look wrong, choose « Réglages de Steam: Classique » until a new version of the theme is out.

**The quick access menu stutters when switching tabs.** Check that the installed version is 2.18 or later (the `version` field of `theme.json`): it gives that menu its own, lighter sheet.

**A third-party plugin looks odd.** Turn the theme off for a moment to compare. If the theme is the cause, open an issue with a screenshot and the plugin's name.

**Choosing a palette in CSS Loader changes nothing.** A console plugin that keeps the chosen look (the Appearance section of ConsoleDeck, NovaHome, MediaDeck…) wins over the theme's option: choose the palette in that section. The theme's option applies when none of those plugins is installed, and always to the notifications and the store.

**Back to Steam's look.** Turn the theme off in CSS Loader: it takes effect at once, without a restart.

**The console freezes completely.** The theme plays no part: it starts no program. On a BC250 running CachyOS, the console can restart on its own after a hard lock: load the FCH hardware watchdog (`modprobe sp5100_tco`, at boot through a small service: CachyOS blacklists it, which only prevents automatic loading), set `RuntimeWatchdogSec=60s` in a file of `/etc/systemd/system.conf.d/`, and turn the kernel's lockup detectors back on in a file of `/etc/sysctl.d/` read after CachyOS's own (`kernel.watchdog`, `kernel.nmi_watchdog`, `kernel.softlockup_panic` and `kernel.hardlockup_panic` set to 1, `kernel.panic` set to 10). To keep a trace of panics, add `efi_pstore.pstore_disable=0` to the kernel command line: it can be read at the next boot in `/var/lib/systemd/pstore/`. Leave `kernel.hung_task_panic` at 0: a long disk write would restart the console for no reason.

**The console no longer starts after an update.** On CachyOS installed on Btrfs with Limine and its snapshots (packages `snapper` and `limine-snapper-sync`), the state from before the update, kernel included, stays in the boot menu. These steps come from the documentation of those tools; they have not been tried on a console that failed.

1. Plug in a keyboard, then turn the console on again. If Limine's menu does not wait, press an arrow key as soon as it shows.
2. Open the “Snapshots” line and pick the latest one from before the update. The console then starts on that day's system and kernel. The games and saves in the home folder do not go back: CachyOS keeps them apart.
3. If everything works, keep that state: open Desktop mode, then “Btrfs Assistant”, and restore that snapshot. Otherwise the next start goes back to the system that failed.
4. Wait for the fix before updating again.

If there is no snapshots line, start from CachyOS's installation USB drive: the disk and the saves can still be read from there.

## Screensaver

The [`screensaver/`](../screensaver/README.en.md) folder holds a matching screensaver: a clock on an ink ground, the emblem and a line in the console's amber, and the covers of the last games played, with no network and no continuous animation. A plugin can give it the console's accent and ink (`settings.json`). It follows Steam's language (24-hour clock in French, the region's custom in English), and a small settings file can set the clock format. It is installed separately, without CSS Loader.

## Repository layout and build

```
themes/BC250 Nova/   the theme, as CSS Loader injects it
  theme.json         name, version, files injected per Steam window, options
  bigpicture.css     Big Picture window and Steam menu
  nova-qam-base.css  quick access menu (lighter sheet)
  nova-qam.css       quick access menu panels
  nova-friends.css   friends and chat
  notifications.css  notifications
  store.css          store and community
  nova-palette-*.css one palette per value of the « Palette » option (Escales is in the other files)
  nova-*.css         one file per value of the other options
themes/BC250 Barre unique/  older companion theme, no longer maintained (see below)
screensaver/         the matching screensaver
assets/              logo
media/               screenshots and illustrations
VERSION, releasehub.json  the repository's version number and description
```

There is nothing to build: the CSS files in `themes/BC250 Nova/` are the complete theme, and they are what you edit to change it. Each file states its role in its header.

These files are produced from working sources that are not published in this repository. In those sources, Steam's classes are written by their readable name; assembly writes each class under the name the current Steam client gives it, which CSS Loader translates after a Steam update with DeckThemes' table, and refuses what would be costly in Big Picture mode (blur, endless animation, `:has()` anchored on the whole page). The colours come from the table of palettes the console's plugins share: none is copied by hand. The names of the Steam menu, which have two forms, are written with an empty comment after the dot (`./**/name`): to the browser it is the class itself, and CSS Loader leaves it alone.

To try a change, edit the relevant CSS file in `~/homebrew/themes/BC250 Nova/`, then reload the themes in CSS Loader.

**BC250 Barre unique** is a small, older theme made for the PS5 Dashboard home screen: a single bar at the top of that home and tiles in the 2:3 format. BC250 Nova does not need it and it is no longer maintained; it stays in the repository for those who still use PS5 Dashboard.

## Credits

BC250 Nova rewrites ideas and values from themes published on [DeckThemes](https://deckthemes.com): Round, Transparency Shadows & More, Top Bar Padding, Centered Game Text, Separator Eradicator, Console Notification (Machine Ready TV), Custom Settings Page, Colored Toggles, Gradient Keyboard, Better Blur, Focus Highlight Color and Button Styled QAM, as well as PS5 Dashboard's layout. Thanks to their authors, and to the [Decky Loader](https://github.com/SteamDeckHomebrew/decky-loader) and [CSS Loader](https://github.com/DeckThemes/SDH-CssLoader) teams.

## License

[MIT](../LICENSE).
