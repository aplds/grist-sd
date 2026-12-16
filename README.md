# Gestion des sections disciplinaires — grist-sd

> **Projet inactif.** Ce dépôt est gelé en version 2.3.2 (tag `v2.3.2`) et
> n'est plus maintenu : les correctifs et les évolutions n'y seront plus
> apportés. L'outil vivant est son dérivé
> **[grist-sd-agri](https://github.com/aplds/grist-sd-agri)**, resserré à
> l'enseignement supérieur agricole public. Un document existant y est repris
> tel quel.

Outil de suivi des sections disciplinaires de l'enseignement supérieur et de
la recherche : affaires, formations de jugement, séances, décisions, recours
et génération des courriers, dans un document Grist.

## Ce qu'il faisait

- **Suivi des affaires** par section : usagers ou enseignants-chercheurs ;
  chronologie des actes, échéances et délais d'appel.
- **Séances** : convocations, composition, quorum, décisions.
- **Documents** : courriers, convocations, rapports et décisions générés
  depuis des trames ; rédaction libre ; registre des actes.
- **Reprise d'un tableur existant** : les données déjà saisies rejoignent
  l'outil par l'import.
- **Exports** : listes et données en CSV ou Excel, calendrier `.ics`,
  rapport d'activité.
- **Deux chartes** : neutre (le défaut) ou marque de l'État.

## Installation (archive)

1. Héberger le dépôt en HTTPS. Le plus simple : GitHub Pages
   (Settings → Pages → branche `main`, dossier racine).
2. Dans un document Grist : **Ajouter au widget → Personnalisé (Custom
   URL)**, coller l'adresse de la page, puis régler l'accès du widget sur
   **Complet (Full access)**.
3. À la première ouverture, initialiser l'établissement, puis reprendre les
  données existantes par l'import.

L'outil fonctionne aussi seul dans un onglet de navigateur (stockage local,
export et import JSON), sans document Grist.

## Limites

- **Plus aucune maintenance** : à utiliser en l'état, ou migrer vers
  [grist-sd-agri](https://github.com/aplds/grist-sd-agri).
- Le widget exige l'accès **Complet** : sans lui, l'outil ne peut ni lire
  ni écrire dans le document.
- Les données livrées avec l'application sont **fictives**.

## Licence

MIT — voir `LICENSE`.
