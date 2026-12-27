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
- Les organes en 3D dans le corps (bouton Organes), avec les bienfaits recherchés et les trajets internes des méridiens jusqu'à eux
- Un catalogue avec recherche par code français ou international (`RP4`, `Rate 4`, `SP4`), nom (`Zusanli`), méridien, partie du corps (`genou`) ou trouble (`toux`)

## Utilisation

| Geste | Effet |
|---|---|
| Glisser à un doigt (ou souris) | Tourner |
| Pincer (ou molette) | Zoomer |
| Toucher un point | Ouvrir sa fiche |

Pour l'utiliser sans connexion, télécharge `meridiens-3d.html` et ouvre-le avec Chrome : tout est dans ce seul fichier.

## Fiabilité

- Les localisations sont résumées d'après la norme 2008 de l'Organisation mondiale de la santé (OMS) sur l'emplacement des points d'acupuncture.
- Les distances viennent de la norme OMS quand elle donne un chiffre. Celles marquées « ≈ » sont estimées sur le modèle 3D.
- Les soins sont traduits et résumés de [TCM Wiki](https://tcmwiki.com). Ce sont des usages traditionnels : pour la plupart, l'efficacité n'est pas prouvée. Ils ne remplacent pas un avis médical.
- Les positions sur le mannequin 3D sont placées d'après ces repères et restent approximatives.
- Les traductions de noms incertaines et les trajets variables selon les auteurs portent la mention « À vérifier ».
- Les traits pointillés sont des parcours schématiques.
- Les trajets internes suivent le *Ling Shu*, chapitre 10, et [TCM Wiki](https://tcmwiki.com) ; leur dessin est schématique.
- La forme et la place des organes sont simplifiées. Le Triple réchauffeur n'est pas un organe anatomique : il est dessiné en trois zones.

## Modifier les données

Les points et les tracés se trouvent dans la partie « 1. DONNÉES » de `meridiens-3d.html`, avec un mode d'emploi en commentaire.

## Composants tiers

- [Three.js](https://threejs.org) r159, licence MIT
- Corps 3D dérivé du maillage de base de [MakeHuman](http://www.makehumancommunity.org), CC0
