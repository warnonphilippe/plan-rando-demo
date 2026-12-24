# Plan Rando

Application de bureau pour Mac et Windows qui prépare des itinéraires vélo (route, gravel, VTT) et de randonnée à pied,
en évitant les territoires où une chasse est annoncée en Wallonie. On décrit la sortie, par exemple « une boucle VTT de
30 km au départ de Marche-en-Famenne, avec beaucoup de sentiers », puis on retouche le tracé en discutant avec
l'assistant ou directement sur la carte.

## Télécharger la version 1.9.4

| Système | Fichier |
|---|---|
| Mac à puce Apple, macOS 13 ou plus récent | [Plan-Rando-1.9.4-arm64.dmg](https://github.com/warnonphilippe/plan-rando-demo/releases/download/v1.9.4/Plan-Rando-1.9.4-arm64.dmg) |
| Windows 64 bits | [Plan-Rando-Setup-1.9.4-x64.exe](https://github.com/warnonphilippe/plan-rando-demo/releases/download/v1.9.4/Plan-Rando-Setup-1.9.4-x64.exe) |

La version Mac est notarisée par Apple. L'installeur Windows n'est pas signé : au premier lancement, SmartScreen affiche
un avertissement. Choisissez « Informations complémentaires », puis « Exécuter quand même ».

Les nouveautés et les empreintes des fichiers sont sur la
[page de la dernière version](https://github.com/warnonphilippe/plan-rando-demo/releases/latest).

## Ce que fait l'application

- Boucles ou trajets d'un point à un autre, avec étapes, distance, dénivelé, difficulté et date de sortie.
- Évitement des territoires de chasse annoncés ce jour-là en Wallonie. En France, seule la saison de chasse est signalée.
- Espaces naturels et zones sensibles pour la faune en Wallonie et en France, contournées sur demande.
- Part de sentiers, de gravier et d'asphalte, profil coloré par pente, état du sol après la pluie, météo et vent.
- RAVeL et Véloroutes de Wallonie affichés sur la carte ; avec une clé Claude ou OpenAI, l'assistant peut y faire passer le
  parcours.
- Points d'eau, cafés et abris le long du parcours.
- Road-book PDF et exports GPX, KML, TCX et GeoJSON.

BRouter calcule tous les itinéraires à partir des données OpenStreetMap, avec le serveur public brouter.de ou, en option,
directement sur l'ordinateur. La recherche de lieux Komoot est facultative et désactivée par défaut.

L'assistant fonctionne avec votre propre clé Claude ou OpenAI, payante à l'usage. Sans clé, l'application calcule les
itinéraires gratuitement, et un modèle à télécharger (environ 2,7 Go) permet de discuter avec elle sur l'ordinateur.

## Vidéo de démonstration

[Voir la vidéo en ligne](https://warnonphilippe.github.io/plan-rando-demo/) (2 min, sans son), ou télécharger
[plan-rando-linkedin.mp4](plan-rando-linkedin.mp4).

Elle a été enregistrée en décembre 2026 avec la version 1.9.1.

## À savoir

- **Données de chasse indicatives :** elles peuvent être incomplètes. Respectez toujours les panneaux et les fermetures
  sur place, et vérifiez l'itinéraire avant de partir.
- **Vie privée :** pas de compte, pas de publicité, et rien n'est envoyé à l'auteur. L'application appelle directement les
  services dont elle a besoin (cartes, calcul, météo, assistant). Elle lit aussi le fichier
  [config.json](config.json) de ce dépôt, qui permet de changer ou de suspendre la recherche d'adresse et l'accès aux
  données OpenStreetMap (Overpass).
- **Licence :** gratuit pour un usage non commercial
  ([PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0)). Ce dépôt ne contient pas le
  code source. Les licences des composants tiers sont livrées avec l'application.
- **Une question ou un problème :** ouvrez une [issue](https://github.com/warnonphilippe/plan-rando-demo/issues).

## Crédits

Cartes et itinéraires : © contributeurs [OpenStreetMap](https://www.openstreetmap.org/copyright) (ODbL), fond de carte
[CyclOSM](https://www.cyclosm.org/), calcul [BRouter](https://brouter.de/brouter/),
points pratiques [Overpass](https://ovp.dresel.systems). Chasse, espaces naturels, RAVeL et
Véloroutes de Wallonie : [Service public de Wallonie](https://geoportail.wallonie.be) (CC BY 4.0). Espaces naturels
en France : IGN – PatriNat (INPN) et Biodiv'Sports (LPO). Météo : [Open-Meteo](https://open-meteo.com) (CC BY 4.0).

Plan Rando n'est affilié ni à Komoot, ni à Strava, ni à Garmin, ni à Anthropic, ni à OpenAI.
