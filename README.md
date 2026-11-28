# 237 Streets of the Worlds

Un jeu vidéo 3D Type GTA basé sur les données réelles géographiques du monde entier. Tous les pays, villes, quartier du monde entier dans un seul jeu vidéo.

[![Soutenir](https://img.shields.io/badge/soutenir-blue?style=for-the-badge)](https://ltwzsija.mychariow.shop/prd_0km48x4s/checkout)
![Version](https://img.shields.io/badge/version-1.0.2-blue)
![License](https://img.shields.io/badge/license-GPL3-green)
![Stars](https://img.shields.io/github/stars/METADIDOMIOFFICIEL/237-Streets-Of-The-Worlds?style=social)
![Issues](https://img.shields.io/github/issues/[METADIDOMIOFFICIEL/237-Streets-Of-The-Worlds])

## 📸 Aperçu 

| Carte du monde | 
|---------|
| ![](/docs/nouvelle-carte.jpg)
| Inondations| 
|---------|
| ![](/docs/flood-douala-ndokotti-v3.png)
| nintendo | 
|---------|
| ![](/docs/manette-nintendo.jpg)
| Manette xbox prise en charge | 
|---------|
| ![](/docs/manette-xbox.jpg)
| Manette playstation prise en charge | 
|---------|
| ![](/docs/manette-playstation.jpg)
| Lumiere la nuit | 
|---------|
| ![](/docs/courant1.jpg)
| Delestages | 
|---------|
| ![](/docs/coupure1.jpg)
| Monfebe vue aerienne | 
|---------|
| ![](/docs/monfebe_vue_aerienne.jpg)
| Conduite de moto | 
|---------|
| ![](/docs/capture-moto.jpeg)
| Telephone virtuel | 
|---------|
| ![](/docs/capture-tel.png)
## Lancer le jeu

Depuis ce dossier :

```sh
npm install
npm run dev
```

Le serveur de développement écoute sur le port `3000`. Pour compiler et prévisualiser le build :

```sh
npm run lint
npm run build
npm run preview
```

Le build statique est créé dans `dist/`. Par défaut, il est servi à la racine du domaine.
Pour le publier sous un sous-chemin :

```sh
STREETS_BASE_PATH="/jeu/" npm run build
```

## Version publique

- Aucun compte ni service Brevola n'est nécessaire.
- Progression, achats et sauvegardes restent dans le stockage local du navigateur.
- Le jeu démarre en exploration libre. Il n'inclut aucun catalogue de missions.
- L'avatar classique personnalisable est le seul modèle de joueur.
- Les motos utilisent des modèles procéduraux; les fichiers GLB de motos ne sont pas inclus.
- Les dialogues restent silencieux et aucun sous-titre n'est affiché.

Les sauvegardes locales ne sont disponibles que sur le même navigateur et le même appareil.

## Ajouter ses missions

Créez `public/user-missions.json` dans votre copie du jeu. Sans ce fichier, l'exploration libre
continue normalement. Le catalogue doit utiliser `version: 1` et peut contenir les groupes
`yaounde`, `corridor` et `douala` (tableaux de missions), ainsi que `kribiFinale`
(une mission ou `null`). Les identifiants de mission doivent être uniques.

Exemple minimal :

```json
{
  "version": 1,
  "yaounde": [
    {
      "id": "livraison-1",
      "codeName": "Livraison",
      "title": "Livrer un colis",
      "cityLabel": "Yaoundé",
      "neighborhood": "Centre",
      "districtLabel": "Centre-ville",
      "description": "Apportez le colis au point indiqué.",
      "rewardFcfa": 500,
      "stages": [
        {
          "id": "depot",
          "kind": "deliver",
          "locationName": "Point de livraison",
          "objective": "Livrer le colis",
          "x": 0,
          "z": 0
        }
      ]
    }
  ]
}
```

Les types complets des missions et étapes sont définis par `CityMissionDef` et `MissionStageDef`
dans `src/types.ts`.

[buy_me_a_coffee](https://ltwzsija.mychariow.shop/prd_0km48x4s/checkout)

Pour telechreger le ode source cliquer sur [237 Streets Of The Worlds](https://metadidomi-global.com/237-streets/) puis sur Open Source vous serez dans une autre page à l'interieur aller dans l'onglet 'Porteurs de projets'.
## Licence

Le projet est distribué sous GNU GPL version 3 uniquement (`GPL-3.0-only`). Consultez le fichier
[LICENSE](./LICENSE) et le [texte officiel de la licence](https://www.gnu.org/licenses/gpl-3.0.txt).
Les composants tiers et certains contenus peuvent avoir leurs propres conditions de licence.
