<p align="center"><img src="assets/logo.svg" alt="Logo : un livre ouvert sous une étoile ambre, sur une tuile d'encre graphite" width="112"></p>

<h1 align="center">BC250 Nova</h1>

<p align="center">Un thème « console de salon » pour Steam en mode Big Picture, à installer avec CSS Loader.</p>

<p align="center"><b>Français</b> · <a href="README.en.md">English</a></p>

<!-- ai-notice -->
> [!IMPORTANT]
> **Projet réalisé avec l'IA, à l'état d'ébauche.** Le code et la documentation de ce dépôt ont été écrits avec l'aide de l'intelligence artificielle. Ce n'est pas un produit fini : il sert à proposer des idées et à montrer ce qu'il est possible de faire. Libre à vous de l'essayer et de le reprendre ; il est fourni sans garantie ni suivi promis.

---

BC250 Nova habille toute l'interface de Steam en mode Big Picture (le mode Jeu) : une encre graphite, une teinte par lieu pour ce qui a le focus (une seule couleur par écran, aucune lueur), des textes lisibles depuis le canapé et rien qui bouge pour rien. Il a été conçu et vérifié sur une console de salon faite maison à partir d'une carte AMD BC250 sous CachyOS ; il convient à tout appareil sous Linux qui utilise Steam en mode Big Picture avec Decky Loader.

Le thème n'est que du CSS : il ne lance aucun programme, n'enregistre rien et ne se connecte à rien.

## Sommaire

- [Aperçu](#aperçu)
- [Fonctionnalités](#fonctionnalités)
- [Compatibilité](#compatibilité)
- [Installation](#installation)
- [Options](#options)
- [Avec les autres plugins](#avec-les-autres-plugins)
- [Performances](#performances)
- [Confidentialité](#confidentialité)
- [Dépannage](#dépannage)
- [Économiseur](#économiseur)
- [Contenu du dépôt et construction](#contenu-du-dépôt-et-construction)
- [Remerciements](#remerciements)
- [Licence](#licence)

## Aperçu

| | |
|---|---|
| ![Bibliothèque de Steam, onglet Favoris : jaquettes aux coins arrondis, la première entourée d'un filet sombre puis d'un filet craie, onglet choisi en pilule ambre, légende du bas avec les pictogrammes en couleur de la manette](media/bibliotheque.jpg) | ![Menu Steam ouvert sur l'accueil : panneau d'encre graphite, entrée « Accueil » en aplat ambre ; puis Bibliothèque, les portes des jeux réunies (Découvrir en tête, Catalogue, Consoles, Magasin Steam, Boutiques avec son icône de devanture), Salons, Vidéos et directs, Amis, Steamcord, Captures, Téléchargements, Paramètres, Marche/arrêt ; l'écran derrière sous un voile sombre](media/menu-steam.jpg) |
| **Bibliothèque** | **Menu Steam** |
| ![Menu d'accès rapide ouvert sur Réglages rapides : rail d'icônes, onglet choisi en ambre, curseur et interrupteur en ambre sur l'encre](media/acces-rapide.jpg) | ![Téléchargements de Steam : espace libre en grand, mises à jour programmées, la ligne focalisée éclaircie et son bouton en ambre](media/telechargements.jpg) |
| **Menu d'accès rapide** | **Téléchargements** |

Dans le menu Steam ci-dessus, Découvrir, Catalogue, Consoles, Boutiques, Salons, Vidéos et directs et Steamcord viennent de plugins, pas du thème ; « Boutiques » est SkullKey, avec l'option qui lui donne ce nom.

**Réglages de Steam**, dans la forme « Console » (option par défaut) : une colonne de rubriques titrée « Réglages avancés de Steam », des icônes redessinées, des textes plus grands, la ligne focalisée en aplat de l'accent.

| | |
|---|---|
| ![Réglages de Steam, page Affichage : la colonne des rubriques, la ligne Résolution en aplat craie (le lieu Paramètres) et sa liste inversée](media/reglages-affichage.jpg) | ![Réglages de Steam, page Notifications : en-têtes en casse normale, la ligne focalisée en aplat craie, son interrupteur cerclé d'encre](media/reglages-notifications.jpg) |
| **Affichage** | **Notifications** |
| ![Réglages de Steam, page Stockage : disque focalisé en aplat craie, barre d'occupation en nuances claires avec sa légende](media/reglages-stockage.jpg) | ![Réglages de Steam, page Système : choix de la langue en aplat craie, canaux de mise à jour, interrupteur « Format 24 heures »](media/reglages-systeme.jpg) |
| **Stockage** | **Système** |

**Notifications** : une bulle à la largeur de son texte, en haut au centre par défaut ; position, taille et style se règlent (voir les [options](#options)).

**Légende du bas** : 16 px, casse normale, pictogrammes aux couleurs de la manette branchée (visible sous la bibliothèque ci-dessus).

## Fonctionnalités

**Une identité visuelle cohérente**

- Une encre graphite à peine chaude partout, au lieu du noir et des dégradés de Steam (bibliothèque, page d'un jeu, téléchargements, recherche, écran de verrouillage et fond des pages compris).
- **Palettes au choix** (option « Palette ») : **Escales** par défaut, une teinte par lieu (ambre à l'accueil et dans la bibliothèque, bleu de Rigel dans les magasins, brique dans les vidéos, lichen chez les amis, bruyère dans les consoles, craie dans les réglages) ; **Veillée** (une lampe ambrée sur une encre brune), **Craie** (le focus toujours en craie), **Ardoise** (une teinte froide grisée) et **Menthe 2026** (l'ancienne couleur du thème). Sur un écran, une seule couleur, réservée à ce qui a le focus : tuiles, boutons, lignes de menu, interrupteurs, curseurs.
- Aucune lueur ni halo : un anneau de focus double (encre puis craie) autour des images, un aplat de l'accent sur la ligne d'une liste ; on voit toujours où agit le bouton A.
- Tous les contrastes mesurés : texte sur l'encre au moins 7:1, texte sur l'accent au moins 7:1, dans chaque palette.
- Police Fira Sans si elle est installée sur le système, sinon celle de Steam.

**Lisible depuis le canapé**

- Textes de 16 px au moins sur les pages en plein écran (15 px pour l'état d'un ami), 15 px dans le menu d'accès rapide, jamais de capitales imposées par le style.
- Légende du bas en 16 px sur une barre de 48 px, pictogrammes de 28 px aux couleurs de la manette.
- Les titres et textes longs passent à la ligne au lieu d'être coupés.

**Toute l'interface**

- **Un nom par lieu** dans le menu Steam : « Magasin Steam » pour le magasin de Steam, « Captures » pour ses captures d'écran — les mêmes mots que l'accueil NovaHome. En anglais : « Steam Store », « Captures ». Dans une autre langue, Steam garde ses mots. SkullKey garde son nom et son icône, sauf avec l'option « SkullKey sous le nom « Boutiques » ».
- La page d'un jeu se mesure sur la page elle-même : la barre Jouer/Installer reste visible quand un plugin affiche un panneau au-dessus. « Dernière utilisation » et « Temps de jeu » se lisent sur toute illustration, même blanche.
- Menu Steam, menu d'accès rapide (onglets de Steam, liste de Decky et panneaux des plugins), bibliothèque, page d'un jeu, téléchargements, succès, fenêtres de dialogue, menus contextuels, clavier virtuel, amis et discussion, magasin et communauté.
- **Réglages de Steam** dans une forme de console : colonne des rubriques titrée « Réglages avancés de Steam », avec icônes redessinées, titres de 32 et 22 px, lignes de 18 px, aides de 16 px, ligne focalisée en aplat de l'accent avec son contrôle inversé. L'aspect plus proche de Steam reste disponible (option « Classique »).
- Notifications de Steam, de Decky et d'Achievement Customizer, réglables en position, taille et style.
- Correctifs pour des plugins courants : SkullKey (page et panneau), Non-Steam Badges, Proton Pulse, HowLongToBeat, DeckyHub.

**Remplace plusieurs thèmes**

BC250 Nova reprend, réécrit avec ses propres valeurs, ce qu'apportent Round, Transparency Shadows & More, Top Bar Padding, Centered Game Text, Separator Eradicator, Console Notification, Custom Settings Page, Colored Toggles, Gradient Keyboard, Better Blur, Focus Highlight Color et Button Styled QAM. Ces thèmes peuvent être désactivés ; s'ils restent actifs, ils ne changent plus rien.

## Compatibilité

| Élément | Version |
|---|---|
| Steam | client du 20 décembre 2026 (version 1797451042) ou plus récent, en mode Big Picture ; vérifié avec la version 1797911173 |
| Decky Loader | 4.0 (vérifié avec 4.0.0) |
| CSS Loader | 2.1 (vérifié avec 2.1.3) |
| Système | Linux avec Steam en mode Big Picture (vérifié sous CachyOS) ; écran 1080p conseillé |

Le thème écrit chaque classe de Steam sous sa forme la plus récente, que CSS Loader traduit d'une mise à jour de Steam à l'autre grâce à la table de traduction de DeckThemes. Le client Steam antérieur au 20 décembre 2026 n'est plus pris en charge depuis la version 2.18 du thème.

## Installation

1. Installer **Decky Loader**, puis **CSS Loader** depuis le magasin de Decky.
2. Récupérer le thème, au choix :
   - l'archive de la [dernière version](https://github.com/GaetRekt/BC250-Console/releases), à décompresser ;
   - ou le dépôt : `git clone https://github.com/GaetRekt/BC250-Console.git`.
3. Copier le dossier `themes/BC250 Nova` dans `~/homebrew/themes/` :

   ```sh
   mkdir -p ~/homebrew/themes
   cp -r "BC250-Console/themes/BC250 Nova" ~/homebrew/themes/
   ```

   Avec l'archive, remplacer `BC250-Console` par le nom du dossier décompressé : `BC250-Console-v` suivi du numéro de version.
4. Ouvrir le menu d'accès rapide, onglet Decky, puis CSS Loader : recharger la liste des thèmes si besoin, et activer **BC250 Nova**.

**Mettre à jour** : refaire la copie de l'étape 3 avec la nouvelle version, par-dessus `~/homebrew/themes/BC250 Nova` et sans supprimer ce dossier, puis recharger les thèmes dans CSS Loader. CSS Loader y garde, dans `config_USER.json`, les options choisies et le fait que le thème est activé : supprimer le dossier les effacerait. Les changements de chaque version sont dans le [journal des modifications](CHANGELOG.md).

**Désinstaller** : désactiver le thème dans CSS Loader, puis supprimer `~/homebrew/themes/BC250 Nova`. Steam retrouve aussitôt son aspect d'origine.

## Options

Les options se règlent dans CSS Loader, sous BC250 Nova. Leurs noms sont en français.

<p align="center"><img src="media/console-interface.svg" alt="Les cinq palettes, chacune sur son encre, son nom dans l'aplat de son accent et, dessous, la teinte de chaque lieu : Escales (par défaut, entourée de l'anneau de focus, six teintes), Veillée, Craie (six repères), Ardoise et Menthe 2026" width="800"></p>

| Option | Valeurs | Par défaut |
|---|---|---|
| Palette | Escales, Veillée, Craie, Ardoise, Menthe 2026 | Escales |
| Position des notifications | haut à gauche, au centre ou à droite ; bas à gauche, au centre ou à droite | Haut au centre |
| Taille des notifications | Compacte, Normale, Grande | Grande |
| Style des notifications | Encre, Verre sans flou (la page ou le jeu se devine au travers), Accent (un bord de 2 px dans l'accent), Sobre (sans logos ni avatars) | Encre |
| Pictogrammes | Steam (ceux de la manette branchée), PlayStation | Steam |
| Masquer Wi-Fi, Bluetooth et mode avion | Oui, Non | Non |
| SkullKey sous le nom « Boutiques » | Oui (son entrée du menu Steam et sa page s'appellent « Boutiques », « Stores » hors du français, avec une icône de devanture), Non | Non |
| Menu translucide | Oui (le jeu se devine derrière le menu d'accès rapide, flou léger derrière les menus de Steam), Non | Non |
| Réglages de Steam | Console (forme de nos pages), Classique (couleurs du thème seulement) | Console |

Sans plugin, les pages de Steam prennent la teinte de l'accueil de la palette choisie. Les palettes « Personnalisée » (teinte et intensité choisies à la manette) et les teintes propres à chaque lieu se règlent dans la section **Apparence** des plugins de la console (voir ci-dessous) : CSS Loader ne propose que des listes.

« Masquer Wi-Fi, Bluetooth et mode avion » sert aux machines qui n'ont qu'une prise Ethernet. Jusqu'à la version 3.0.9 du thème, elle était activée par défaut : une installation plus ancienne garde son réglage.

<p align="center"><img src="media/nova-menu-translucide.jpg" alt="Option « Menu translucide » : le menu d'accès rapide en encre à 82 %, la bibliothèque se devine derrière sous un léger flou ; la tête du panneau reste pleine" width="560"><br>Option « Menu translucide »</p>

## Avec les autres plugins

BC250 Nova fonctionne seul. Il pose aussi des variables CSS (`--cx-accent`, `--cx-ink`, `--cx-place`, `--cx-radius`…) que des plugins Decky peuvent lire pour prendre la même apparence, et il suit `--cx-text-scale`, `--cx-motion` et `--cx-density` quand un plugin les pose.

Les plugins de la console partagent avec le thème une même table de palettes et une section **Apparence** commune (palette, teinte de chaque lieu, encre, taille du texte, animations réduites, densité), qui règle toute la console ou un seul plugin. Quand l'un d'eux est installé, l'apparence choisie dans cette section l'emporte sur l'option « Palette » du thème, et chaque page prend la teinte de son lieu :

| Avec | Ce qui change | Sans lui |
|---|---|---|
| [ConsoleDeck](https://github.com/GaetRekt/ConsoleDeck) | Lieu « Paramètres ». Sa page Apparence règle aussi les notifications, les pictogrammes et les icônes Wi-Fi et Bluetooth du thème. Il donne à l'économiseur la langue, le format de l'heure et les couleurs de la console. | Les options se règlent dans CSS Loader ; l'économiseur garde ses propres valeurs |
| [NovaHome](https://github.com/GaetRekt/NovaHome) | Lieux de l'accueil, de Découvrir et des amis | Les pages de Steam gardent la teinte de l'accueil |
| [MediaDeck](https://github.com/GaetRekt/MediaDeck) | Lieu des vidéos et directs | Rien ne change ailleurs |
| [GameDeck](https://github.com/GaetRekt/GameDeck) | Lieu des magasins | Rien ne change ailleurs |
| [ROMDeck](https://github.com/GaetRekt/ROMDeck), [DeckLink](https://github.com/GaetRekt/DeckLink), [SplitDeck](https://github.com/GaetRekt/SplitDeck) | Leurs pages reprennent les couleurs posées par le thème ou par les plugins ci-dessus | Rien ne change ailleurs |

Sans le thème, chacun de ces plugins garde ses propres couleurs.

Le thème lit ces couleurs sur la page elle-même : les éléments de Steam qu'il habille dans la page d'un plugin (onglets, boutons, lignes de réglage) prennent la teinte de cette page, même quand elle diffère de celle de l'écran autour (un panneau de GameDeck dans le menu d'accès rapide, un plugin réglé à part). Un écran n'a ainsi qu'une teinte.

Les plugins d'autres auteurs gardent leur propre apparence, sauf les correctifs listés dans les [fonctionnalités](#fonctionnalités). Le thème ne pose aucune règle globale qui changerait la mise en page d'un plugin.

## Performances

- Les mouvements sont des transformations ou des opacités, que la carte graphique compose sans redessiner la page, sauf l'apparition de l'anneau de focus (160 ms) ; aucune animation ne tourne au repos.
- Aucun flou, sauf avec l'option « Menu translucide » (8 px, seulement derrière les menus de Steam, jamais sur un jeu).
- Aucun sélecteur `:has()` coûteux : passer d'un onglet à l'autre du menu d'accès rapide prend une image de 67 ms au plus, comme sans thème ; la colonne des Réglages de Steam suit le focus en 100 ms au plus.
- En jeu, le thème ne coûte rien tant que les menus de Steam sont fermés.

## Confidentialité

- **Ce qui est enregistré** : rien par le thème. CSS Loader garde, dans ses propres réglages, le fait que le thème est activé et les options choisies.
- **Ce qui sort sur le réseau** : rien. Le thème ne charge aucune police ni image distante ; les seules images qu'il utilise sont les pictogrammes de manette fournis par Steam. CSS Loader télécharge de son côté la table de traduction des classes de Steam depuis DeckThemes, comme pour tout thème.
- Le thème ne masque ni ne modifie aucun nom, avatar ou image d'un ami : il ne change que des cadres, des couleurs et le focus.

## Dépannage

**Le thème n'apparaît pas dans CSS Loader.** Vérifier que le fichier `~/homebrew/themes/BC250 Nova/theme.json` existe (et non `~/homebrew/themes/BC250 Nova/BC250 Nova/theme.json`) et qu'il appartient à votre utilisateur, puis recharger les thèmes dans CSS Loader ou redémarrer Decky.

**Le Wi-Fi ou le Bluetooth a disparu du menu d'accès rapide.** L'option était activée par défaut jusqu'à la version 3.0.9 du thème, et une mise à jour garde les réglages. Passer l'option « Masquer Wi-Fi, Bluetooth et mode avion » à « Non ».

**Après une mise à jour de Steam, une page a perdu son style.** Redémarrer Decky : CSS Loader recharge alors sa table de traduction. Si les Réglages de Steam s'affichent mal, choisir l'option « Réglages de Steam : Classique » en attendant une nouvelle version du thème.

**Le menu d'accès rapide saccade en changeant d'onglet.** Vérifier que la version installée est la 2.18 ou plus récente (champ `version` de `theme.json`) : elle donne à ce menu sa propre feuille, allégée.

**Un plugin tiers a un rendu étrange.** Désactiver le thème un instant pour comparer. Si le problème vient du thème, ouvrir un ticket avec une capture et le nom du plugin.

**Choisir une palette dans CSS Loader ne change rien.** Un plugin de la console qui garde l'apparence choisie (section Apparence de ConsoleDeck, NovaHome, MediaDeck…) l'emporte sur l'option du thème : choisir la palette dans cette section. L'option du thème s'applique quand aucun de ces plugins n'est installé, et toujours aux notifications et au magasin.

**Revenir à l'aspect de Steam.** Désactiver le thème dans CSS Loader : l'effet est immédiat, sans redémarrage.

**La console se fige complètement.** Le thème n'y est pour rien : il ne lance aucun programme. Sur une BC250 sous CachyOS, la console peut redémarrer seule après un blocage : charger le chien de garde matériel du FCH (`modprobe sp5100_tco`, au démarrage par un petit service : CachyOS le met en liste noire, ce qui n'empêche qu'un chargement automatique), poser `RuntimeWatchdogSec=60s` dans un fichier de `/etc/systemd/system.conf.d/`, et rallumer les détecteurs de blocage du noyau dans un fichier de `/etc/sysctl.d/` lu après celui de CachyOS (`kernel.watchdog`, `kernel.nmi_watchdog`, `kernel.softlockup_panic` et `kernel.hardlockup_panic` à 1, `kernel.panic` à 10). Pour garder une trace des paniques, ajouter `efi_pstore.pstore_disable=0` à la ligne de commande du noyau : elle se lit au démarrage suivant dans `/var/lib/systemd/pstore/`. Laisser `kernel.hung_task_panic` à 0 : une longue écriture sur le disque redémarrerait la console sans raison.

**La console ne démarre plus après une mise à jour.** Sur CachyOS installé en Btrfs avec Limine et ses instantanés (paquets `snapper` et `limine-snapper-sync`), l'état d'avant la mise à jour, noyau compris, reste au menu de démarrage. Cette marche à suivre est tirée de la documentation de ces outils ; elle n'a pas été essayée sur une console en panne.

1. Brancher un clavier, puis rallumer la console. Si le menu de Limine ne s'arrête pas, appuyer sur une flèche dès qu'il paraît.
2. Ouvrir la ligne des instantanés (« Snapshots ») et choisir le plus récent d'avant la mise à jour. La console démarre alors sur le système et le noyau de ce jour-là. Les jeux et les sauvegardes du dossier personnel ne reculent pas : CachyOS les garde à part.
3. Si tout marche, garder cet état : ouvrir le mode Bureau, puis « Btrfs Assistant », et restaurer cet instantané. Sans cela, le démarrage suivant reprend le système en panne.
4. Attendre la correction avant de refaire la mise à jour.

Si la ligne des instantanés manque, démarrer sur la clé d'installation de CachyOS : le disque et les sauvegardes y restent lisibles.

## Économiseur

Le dossier [`screensaver/`](screensaver/README.md) contient un économiseur d'écran assorti : une horloge sur fond d'encre, l'emblème et un trait à l'ambre de la console, et les jaquettes des derniers jeux joués, sans réseau et sans animation continue. Un plugin peut lui donner l'accent et l'encre de la console (`settings.json`). Il suit la langue de Steam (l'heure sur 24 h en français, selon l'usage de la région en anglais) et un petit fichier de réglage permet d'imposer le format de l'heure. Il s'installe à part, sans CSS Loader.

## Contenu du dépôt et construction

```
themes/BC250 Nova/   le thème, tel que CSS Loader l'injecte
  theme.json         nom, version, fichiers injectés par fenêtre de Steam, options
  bigpicture.css     fenêtre Big Picture et menu Steam
  nova-qam-base.css  menu d'accès rapide (feuille allégée)
  nova-qam.css       panneaux du menu d'accès rapide
  nova-friends.css   amis et discussion
  notifications.css  notifications
  store.css          magasin et communauté
  nova-palette-*.css une palette par valeur de l'option « Palette » (Escales est dans les autres fichiers)
  nova-*.css         un fichier par valeur des autres options
themes/BC250 Barre unique/  ancien thème complémentaire, non maintenu (voir ci-dessous)
screensaver/         l'économiseur d'écran assorti
assets/              logo
media/               captures et illustrations
VERSION, releasehub.json  numéro de version et description du dépôt
```

Il n'y a rien à construire : les fichiers CSS de `themes/BC250 Nova/` sont le thème complet, et c'est eux qu'il faut modifier pour le changer. Chaque fichier dit en tête son rôle.

Ces fichiers sont produits à partir de sources de travail qui ne sont pas publiées dans ce dépôt. Dans ces sources, les classes de Steam sont écrites par leur nom lisible ; l'assemblage écrit chaque classe sous le nom que lui donne le client Steam actuel, que CSS Loader traduit après une mise à jour de Steam avec la table de DeckThemes, et refuse ce qui coûterait cher en mode Big Picture (flou, animation sans fin, `:has()` ancré sur toute la page). Les couleurs viennent de la table de palettes que partagent les plugins de la console : aucune n'est recopiée à la main. Les noms du menu Steam, qui ont deux formes, sont écrits avec un commentaire vide après le point (`./**/nom`) : pour le navigateur c'est la classe elle-même, et CSS Loader n'y touche pas.

Pour essayer une modification, éditer le fichier CSS concerné dans `~/homebrew/themes/BC250 Nova/`, puis recharger les thèmes dans CSS Loader.

**BC250 Barre unique** est un petit thème plus ancien, prévu pour l'accueil PS5 Dashboard : une seule barre en haut de cet accueil et des tuiles au format 2:3. BC250 Nova n'en a pas besoin et il n'est plus maintenu ; il reste dans le dépôt pour qui utilise encore PS5 Dashboard.

## Remerciements

BC250 Nova réécrit des idées et des valeurs de thèmes publiés sur [DeckThemes](https://deckthemes.com) : Round, Transparency Shadows & More, Top Bar Padding, Centered Game Text, Separator Eradicator, Console Notification (Machine Ready TV), Custom Settings Page, Colored Toggles, Gradient Keyboard, Better Blur, Focus Highlight Color et Button Styled QAM, ainsi que la mise en page de PS5 Dashboard. Merci à leurs auteurs, et aux équipes de [Decky Loader](https://github.com/SteamDeckHomebrew/decky-loader) et de [CSS Loader](https://github.com/DeckThemes/SDH-CssLoader).

## Licence

[MIT](LICENSE).
