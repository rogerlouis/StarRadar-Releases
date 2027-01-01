![StarRadar, 3D radar for Star Citizen](images/couverture.jpg)

# StarRadar

| [English version](#english-version) | [Version française](#version-française) |
| :---: | :---: |
| [Read the description in English](#english-version) | [Lire la description en français](#version-française) |

## English version

StarRadar is a free, unofficial companion app for Star Citizen on Windows: a 3D radar, an interactive starmap and an in-game overlay, driven by the game's own telemetry. It also reads the game log and the text shown on screen, changes nothing in the game and sends it no commands.

**[Download StarRadar 0.14.10](https://github.com/rogerlouis/StarRadar-Releases/releases/latest/download/StarRadar.zip)** (Windows 10 or 11, 64-bit)

> **A problem, an idea, an opinion?** Please [open an issue](https://github.com/rogerlouis/StarRadar-Releases/issues), even for a small thing: your feedback is what moves StarRadar forward. In the app, **Report a problem** prepares a file you can attach.

- **3D radar**: a bubble of up to 100 km around your ship, with terrain, stations and allies.
- **3D starmap**: Star Citizen's Stanton, Pyro and Nyx systems, with their planets, moons, stations, outposts and jump points.
- **Planets up close**: the terrain, forests, bushes and rocks of Star Citizen, following the local climate.
- **Live telemetry**: quantum travel, heading, altitude, shields and body status.
- **Overlay**: the radar on top of the game in Borderless window mode, with nothing injected into the game.
- **Group tracking**: share position, orientation, ship and alerts with your friends or org in real time, through a server one of you hosts. Everyone picks a role, shown by an icon. Private groups can set a rally point.
- **Keyboard shortcuts**: one key per alert type and per view, without leaving the game.

> **⚠️ Position and orientation are not 100% accurate.** Star Citizen's telemetry does not provide everything needed to locate and orient your ship. StarRadar works out the rest from the game log and what is shown on screen, so offsets can appear, for you and for your allies. The estimated position error is shown under the ship: green, under 2 km; yellow, under 10 km; orange, under 60 km; red, unreliable. Aiming at two or three quantum markers in different directions reduces it.
>
> To limit these offsets, StarRadar recalibrates itself while you play:
> - **position**: the quantum markers you aim at, the end of a jump, places and objectives named by the game, and your height above the terrain when flying low;
> - **orientation**: the HUD's artificial horizon near a planet or moon, and the sky in open space, when it can be recognised.

### The Star Citizen radar and starmap in pictures

| [![The radar above New Babbage, Star Citizen](images/radar-new-babbage.jpg)](images/radar-new-babbage.jpg)<br>The radar above New Babbage | [![Near Seraphim Station, above Crusader, Star Citizen](images/radar-seraphim.jpg)](images/radar-seraphim.jpg)<br>Near Seraphim Station, above Crusader |
| :---: | :---: |
| [![During a quantum jump, Star Citizen](images/saut-quantum.jpg)](images/saut-quantum.jpg)<br>During a quantum jump | [![A jump point between Pyro and Nyx, Star Citizen](images/jump-point.jpg)](images/jump-point.jpg)<br>A jump point between Pyro and Nyx |
| [![The starmap, here Crusader and its surroundings, Star Citizen](images/starmap-crusader.jpg)](images/starmap-crusader.jpg)<br>The starmap, here Crusader and its surroundings | [![Lorville up close, Star Citizen](images/lorville.jpg)](images/lorville.jpg)<br>Lorville up close |
| [![The wheel used to place an alert](images/alertes.jpg)](images/alertes.jpg)<br>The wheel used to place an alert | [![Body status and injuries, on foot](images/mon-corps.jpg)](images/mon-corps.jpg)<br>Body status and injuries, on foot |

Pictures of the app in demo mode, with its French interface: the positions, alerts and injuries are made up. Click a picture to enlarge it.

### StarRadar and Star Citizen on video

| [![Flying over New Babbage, Star Citizen](images/video-survol-new-babbage.webp)](videos/survol-new-babbage.webp)<br>Flying over New Babbage ([mp4](videos/survol-new-babbage.mp4?raw=true)) | [![Allies and an alert](images/video-allies-et-alerte.webp)](videos/allies-et-alerte.webp)<br>Allies and an alert ([mp4](videos/allies-et-alerte.mp4?raw=true)) |
| :---: | :---: |
| [![A quantum jump to Hurston](images/video-saut-quantum.webp)](videos/saut-quantum.webp)<br>A quantum jump to Hurston ([mp4](videos/saut-quantum.mp4?raw=true)) | [![A jump point, from Stanton to Nyx](images/video-jump-point.webp)](videos/jump-point.webp)<br>A jump point, from Stanton to Nyx ([mp4](videos/jump-point.mp4?raw=true)) |
| [![The starmap, from all systems to Orison, Star Citizen](images/video-starmap.webp)](videos/starmap.webp)<br>The starmap, from all systems to Orison ([mp4](videos/starmap.mp4?raw=true)) | [![Body status as the pulse rises](images/video-mon-corps.webp)](videos/mon-corps.webp)<br>Body status as the pulse rises ([mp4](videos/mon-corps.mp4?raw=true)) |

Click a preview to watch the whole video. The "mp4" link downloads the high-quality version. The flight and the allies are made up, and the jumps are shortened.

### Installing StarRadar for Star Citizen

1. Unzip the file into a folder, then run `starradar.exe`.
2. In the Star Citizen options (Comms, FOIP, VR & Head Tracking), turn on telemetry and choose a key. StarRadar then reads it by itself on this PC.
3. Follow the guide that opens on the first start. To see your allies, it asks for the address and key of the sharing server, given by whoever hosts it.

The interface is in English or French: StarRadar asks at the first start, and the first line of the settings changes it. StarRadar looks for its updates here and asks before installing them. The zip also contains the sharing server, for Windows and Linux, and an English manual, `README.en.md`.

### Supporting the project

StarRadar is free and will stay free. Donations are optional: they support development and unlock nothing, no early access and no priority support. They go to the author of StarRadar, sillios on Ko-fi. Roberts Space Industries (RSI) neither collects nor endorses them.

[![Support StarRadar on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/sillios)

### Personal data

- **On your PC**: StarRadar reads the telemetry, the game log and the text shown on screen. Everything stays on your PC while sharing is off, which is the default.
- **With sharing on**: your player name, role, position, heading, ship, its shields, your destination unless you hide it, your alerts and the markers you share go to the server you chose, then to the players in your group. The server keeps them in memory only: an alert for 12 hours at most, a marker until it is removed or until the group has been empty for 30 days. Nothing is written to disk there.
- **Internet**: StarRadar downloads the list of places and its updates from GitHub, and sends nothing about you.
- **Contact**: for any question about your data, [open an issue](https://github.com/rogerlouis/StarRadar-Releases/issues). Issues are public, so write nothing personal there.

### Good to know

StarRadar reads the game's official telemetry, its log and what is shown on screen. It changes nothing in the game and sends it no commands.

This repository only contains the published programs. The `.json` files describe the latest version of each one, with its signature: StarRadar and its servers refuse any file that is not signed by the author.

StarRadar is an unofficial fan project. It is neither affiliated with nor endorsed by Cloud Imperium Games or Roberts Space Industries. Star Citizen® is a trademark of Cloud Imperium Rights LLC.

---

## Version française

StarRadar est un outil compagnon gratuit pour Star Citizen, une extension non officielle qui tourne à côté du jeu ou par-dessus, en overlay. Il lit la télémétrie du jeu pour afficher ton vaisseau et tes alliés sur un radar 3D et une carte de Stanton, Pyro et Nyx.

**[Télécharger StarRadar 0.14.10](https://github.com/rogerlouis/StarRadar-Releases/releases/latest/download/StarRadar.zip)** (Windows 10 ou 11, 64 bits)

> **Un souci, une idée, un avis ?** N'hésite pas à [ouvrir une issue](https://github.com/rogerlouis/StarRadar-Releases/issues), même pour un détail : j'attends vos retours, ce sont eux qui font avancer StarRadar. Dans l'application, **Signaler un problème** prépare un fichier à y joindre.

- **Radar** : une bulle de 100 km au maximum autour de ton vaisseau, avec le relief, les stations et les alliés.
- **Starmap de Star Citizen** : Stanton, Pyro et Nyx, avec leurs planètes, leurs stations et leurs avant-postes.
- **Planètes de près** : le relief, les forêts, les buissons et les rochers de Star Citizen, selon le climat de l'endroit.
- **Télémétrie en direct** : le trajet quantique, le cap, l'altitude, les boucliers et l'état du corps, lus dans les données que le jeu fournit.
- **Overlay** : le radar par-dessus le jeu, en mode de fenêtre Borderless, sans rien injecter dans Star Citizen.
- **Groupe** : la position, l'orientation, le vaisseau et les boucliers de tes alliés, et des alertes à partager avec eux. Chacun choisit son rôle, montré par une icône. Un groupe privé peut poser un point de ralliement.
- **Raccourcis clavier** : une touche par type d'alerte et par vue, sans quitter le jeu.

> **⚠️ La position et l'orientation ne sont pas justes à 100 %.** La télémétrie de Star Citizen ne donne pas toutes les informations nécessaires pour situer et orienter ton vaisseau. StarRadar calcule ce qui manque avec le journal du jeu et ce qui est affiché à l'écran, donc des écarts peuvent apparaître, pour toi comme pour tes alliés. La marge d'erreur estimée de la position est affichée sous le vaisseau : verte, moins de 2 km ; jaune, moins de 10 km ; orange, moins de 60 km ; rouge, peu fiable. Viser deux ou trois points de quantum, dans des directions différentes, la réduit.
>
> Pour limiter ces écarts, StarRadar se recale tout seul pendant le jeu :
> - **position** : les points de quantum que tu vises, l'arrivée d'un saut, les lieux et objectifs nommés par le jeu, et la hauteur au-dessus du relief en vol bas ;
> - **orientation** : l'horizon artificiel du HUD près d'un astre, et le ciel dans l'espace, quand il est reconnaissable.

### Le radar et la starmap de Star Citizen en images

| [![Le radar au-dessus de New Babbage, Star Citizen](images/radar-new-babbage.jpg)](images/radar-new-babbage.jpg)<br>Le radar au-dessus de New Babbage | [![Près de Seraphim Station, au-dessus de Crusader, Star Citizen](images/radar-seraphim.jpg)](images/radar-seraphim.jpg)<br>Près de Seraphim Station, au-dessus de Crusader |
| :---: | :---: |
| [![Pendant un saut quantum, Star Citizen](images/saut-quantum.jpg)](images/saut-quantum.jpg)<br>Pendant un saut quantum | [![Un jump point entre Pyro et Nyx, Star Citizen](images/jump-point.jpg)](images/jump-point.jpg)<br>Un jump point entre Pyro et Nyx |
| [![La starmap, ici Crusader et ses environs, Star Citizen](images/starmap-crusader.jpg)](images/starmap-crusader.jpg)<br>La starmap, ici Crusader et ses environs | [![Lorville vue de près, Star Citizen](images/lorville.jpg)](images/lorville.jpg)<br>Lorville vue de près |
| [![La roue pour placer une alerte](images/alertes.jpg)](images/alertes.jpg)<br>La roue pour placer une alerte | [![L'état du corps et les blessures, à pied](images/mon-corps.jpg)](images/mon-corps.jpg)<br>L'état du corps et les blessures, à pied |

Images de l'application en mode démonstration : les positions, les alertes et les blessures sont fictives. Clique sur une image pour l'agrandir.

### StarRadar et Star Citizen en vidéo

| [![Survol de New Babbage, Star Citizen](images/video-survol-new-babbage.webp)](videos/survol-new-babbage.webp)<br>Survol de New Babbage ([mp4](videos/survol-new-babbage.mp4?raw=true)) | [![Des alliés et une alerte](images/video-allies-et-alerte.webp)](videos/allies-et-alerte.webp)<br>Des alliés et une alerte ([mp4](videos/allies-et-alerte.mp4?raw=true)) |
| :---: | :---: |
| [![Un saut quantum vers Hurston](images/video-saut-quantum.webp)](videos/saut-quantum.webp)<br>Un saut quantum vers Hurston ([mp4](videos/saut-quantum.mp4?raw=true)) | [![Un jump point, de Stanton à Nyx](images/video-jump-point.webp)](videos/jump-point.webp)<br>Un jump point, de Stanton à Nyx ([mp4](videos/jump-point.mp4?raw=true)) |
| [![La starmap, de tous les systèmes à Orison, Star Citizen](images/video-starmap.webp)](videos/starmap.webp)<br>La starmap, de tous les systèmes à Orison ([mp4](videos/starmap.mp4?raw=true)) | [![L'état du corps, quand le pouls monte](images/video-mon-corps.webp)](videos/mon-corps.webp)<br>L'état du corps, quand le pouls monte ([mp4](videos/mon-corps.mp4?raw=true)) |

Clique sur un aperçu pour voir la vidéo entière. Le lien « mp4 » télécharge la version en haute qualité. Le vol et les alliés sont fictifs, et les sauts sont raccourcis.

### Installer StarRadar pour Star Citizen

1. Décompresser le zip dans un dossier, puis lancer `starradar.exe`.
2. Dans les options de Star Citizen (Comms, FOIP, VR & Head Tracking), activer la télémétrie et choisir une clé. StarRadar la lit ensuite tout seul sur ce PC.
3. Suivre le guide qui s'ouvre au premier lancement. Pour voir ses alliés, il demande l'adresse et la clé du serveur de partage, données par celui qui le tient.

L'interface est en français ou en anglais, au choix dans les réglages. StarRadar cherche ses mises à jour ici et demande avant de les installer. Le zip contient aussi le serveur de partage, pour Windows et Linux, et le mode d'emploi complet.

### Soutenir le projet

StarRadar est gratuit et le restera. Les dons sont facultatifs : ils soutiennent le développement et ne débloquent rien, ni accès anticipé ni aide prioritaire. Ils vont à l'auteur de StarRadar, sillios sur Ko-fi. Roberts Space Industries (RSI) ne collecte pas ces dons et ne les approuve pas.

[![Soutenir StarRadar sur Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/sillios)

### Données personnelles

- **Sur ton PC** : StarRadar lit la télémétrie, le journal du jeu et le texte affiché à l'écran. Tout reste sur ton PC tant que le partage est coupé, et il l'est au départ.
- **Avec le partage** : ton pseudo, ton rôle, ta position, ton orientation, ton vaisseau, ses boucliers, ta destination si tu ne la caches pas, tes alertes et les repères que tu partages vont au serveur que tu as choisi, puis aux joueurs de ton groupe. Le serveur ne les garde qu'en mémoire : une alerte 12 heures au plus, un repère jusqu'à son retrait ou 30 jours sans personne dans le groupe. Rien n'y est écrit sur disque.
- **Internet** : StarRadar télécharge la liste des lieux et ses mises à jour depuis GitHub, sans rien envoyer sur toi.
- **Contact** : pour toute question sur tes données, [ouvre une issue](https://github.com/rogerlouis/StarRadar-Releases/issues). Elles sont publiques : n'y écris rien de personnel.

### Bon à savoir

StarRadar lit la télémétrie officielle du jeu, son journal et ce qui est affiché à l'écran. Il ne modifie rien dans le jeu et ne lui envoie aucune commande.

Ce dépôt ne contient que les programmes publiés. Les fichiers `.json` décrivent la dernière version de chacun, avec sa signature : StarRadar et ses serveurs refusent tout fichier qui n'est pas signé par l'auteur.

StarRadar est un projet de fan, non officiel. Il n'est ni affilié à Cloud Imperium Games ou Roberts Space Industries, ni approuvé par eux. Star Citizen® est une marque de Cloud Imperium Rights LLC.
