# Méridiens 3D

Application web en français pour apprendre les méridiens et les points d'acupuncture sur un corps en 3D, sur téléphone Android et PC.

**➜ Ouvrir l'appli : https://dorbish.github.io/meridiens-3d/**

> ⚠️ **Positions approximatives, outil d'apprentissage, ne pas utiliser pour piquer.**

## Contenu

- Les 8 vaisseaux extraordinaires, avec leurs points d'ouverture mis en évidence
- Les 12 méridiens principaux
- 361 points : code, pinyin, nom français, méridien et localisation anatomique en cun
- Les bienfaits recherchés et les soins associés à chaque point, selon la tradition
- La distance en cun entre chaque point et ses voisins
- Le chemin animé de chaque méridien : une lumière le parcourt sur le corps et la caméra la suit (bouton ▶)
- Un catalogue avec recherche par code (`SP4`, `Rate 4`, `RP4`), nom (`Zusanli`), méridien partie du corps (`genou`) ou trouble (`toux`)

## Utilisation

| Geste | Effet |
|---|---|
| Glisser à un doigt (ou souris) | Tourner |
| Pincer (ou molette) | Zoomer |
| Toucher un point | Ouvrir sa fiche |

Pour l'utiliser sans connexion, télécharge `meridiens-3d.html` et ouvre-le avec Chrome : tout est dans ce seul fichier.

## Fiabilité

- Les localisations sont résumées d'après la norme OMS 2008 (*WHO Standard Acupuncture Point Locations in the Western Pacific Region*).
- Les distances viennent de la norme OMS quand elle donne un chiffre. Celles marquées « ≈ » sont estimées sur le modèle 3D.
- Les soins sont traduits et résumés de [TCM Wiki](https://tcmwiki.com). Ce sont des usages traditionnels : pour la plupart, l'efficacité n'est pas prouvée. Ils ne remplacent pas un avis médical.
- Les positions sur le mannequin 3D sont placées d'après ces repères et restent approximatives.
- Les traductions de noms incertaines et les trajets variables selon les auteurs portent la mention « À vérifier ».
- Les traits pointillés sont des parcours schématiques.

## Modifier les données

Les points et les tracés se trouvent dans la partie « 1. DONNÉES » de `meridiens-3d.html`, avec un mode d'emploi en commentaire.

## Composants tiers

- [Three.js](https://threejs.org) r159, licence MIT
- Corps 3D dérivé du maillage de base de [MakeHuman](http://www.makehumancommunity.org), CC0
