# G lu, G pas lu — dossier de travail

Le journal culturel : la page mère et ses quatre sites. Ce dossier est la version de référence.
Il est rangé sur le Mac dans Bureau › Claude Remote › G lu, et relié à GitHub.

## En ligne

- **Site** : https://viktorcohen-web.github.io/g-lu/ (GitHub Pages, publié depuis la branche `main`)
- **Dépôt** : https://github.com/viktorcohen-web/g-lu (public)
- **Feuille de route** : https://claude.ai/artifact/GS1UqxpKeyBdHTyhupqW9G (artefact Claude, privé)

Pour publier une modification : commit, puis push sur `main`. Le site se met à jour en une à deux minutes.
L'outil `gh` (GitHub en ligne de commande) est installé dans `~/.local/bin`.
Les commits utilisent l'adresse noreply GitHub du compte, jamais l'e-mail perso.

## Structure

```
G lu/
├── index.html           ← page mère « j'ai lu, vu, maté, écouté »
├── lu/index.html        ← J'ai lu, j'ai pas lu (livres)
├── vu/index.html        ← J'ai vu, j'ai pas vu (cinéma)
├── mate/index.html      ← J'ai maté, j'ai pas maté (séries)
├── ecoute/index.html    ← J'ai écouté, j'ai pas écouté (musique)
├── assets/              ← fichiers partagés (vidéo d'intro de J'ai lu)
├── da/planches/         ← sources des planches DA (Mère, Vu, Maté, Écouté, test « g »)
├── docs/                ← chantiers, making-of, rapports de nuit, bilan de la version dev
└── video/               ← sources brutes du film d'intro (en local seulement, hors Git)
```

Chaque site tient dans un seul fichier HTML (données comprises). On l'ouvre d'un double-clic,
et la page mère ouvre les sites par des liens relatifs (`lu/index.html`…). Ces liens marchent
à la fois en local et une fois le dossier publié tel quel.

## Branches Git

- `main` : les versions en ligne.
- `dev` : la version dev de J'ai lu (époques revues, outils de travail), dans `lu/index.html`.
  On passe de l'une à l'autre avec `git switch main` / `git switch dev`.

## Anciennes versions (artefacts Claude, avant GitHub)

| Site | Lien |
|---|---|
| Page mère | https://claude.ai/artifact/DfGnz6kXr7ZbsPTivUszSL |
| J'ai lu | https://claude.ai/artifact/VYakcDjcVa6UKUbeBjaauz |
| J'ai lu · dev | https://claude.ai/artifact/2MXA6ZEKA7NCBwHRFxkEPU |
| J'ai vu | https://claude.ai/artifact/CmEPPwP4rU6oi8VSdx55NK |
| J'ai maté | https://claude.ai/artifact/GRm4vL9K3F1GyAKrPGTDyq |
| J'ai écouté | https://claude.ai/artifact/Mt23yMegT6G3MRqeyMndfH |
| Planches DA | https://claude.ai/artifact/USBPSqYc4ak6EPt9mmdNaS |

Dans la page mère publiée sur Claude, les cartes pointent vers ces liens. Dans le dépôt,
elles pointent vers les dossiers voisins.

## À savoir avant de reprendre

- **Vidéo d'intro de J'ai lu** : `assets/intro.mp4` / `assets/intro.webm`, identiques aux fichiers
  de `video/` (le webm est identique à celui en ligne ; le mp4 est un encodage voisin).
- **Données cochées** : chaque adresse (artefact Claude, github.io, fichier local) garde ses propres coches.
  Pour les rapatrier sur github.io : exporter depuis l'ancienne version, puis importer.
  Les branches `main` et `dev` de J'ai lu utilisent les mêmes clés (`jailu:…`), donc elles partagent les mêmes coches.
- **Pochettes (J'ai écouté)** : elles sont chargées depuis le Cover Art Archive, il faut une connexion.
- **Planches DA** : les fichiers `.dc.html` sont les sources du canevas Design. Ils ne s'affichent
  bien que dans l'artefact en ligne.
- **Nom du site séries** : « maté » double « vu ». « suivi » a été proposé, mais rien n'est tranché.
  Le dossier s'appelle encore `mate`.

## Direction artistique retenue (planches de novembre)

- **Page mère** : cadre neutre (EB Garamond / Instrument Sans). Le titre est à quatre voix,
  chaque verbe dans la police et la couleur de son site.
- **Lu** : « Le Fichier », fiche de bibliothèque à tampons, Garamond, terre `#B5472F`. Pas trop beige.
- **Vu** : « Le générique ». Titres en Bodoni Moda, réalisateurs en Jost, données en Courier Prime, ambre `#E8A43C`.
- **Maté** : « Antiope », interface télétexte. Bricolage Grotesque, Atkinson Hyperlegible Next,
  Martian Mono, Doto, jaune `#FFD83A`, mode nuit seulement.
- **Écouté** : « Face A », pochette de disque. Archivo (condensé pour les noms), Newsreader italique
  pour les albums, outremer `#2433B8`.

Les planches n'ont pas encore été appliquées aux sites.

## Feuille de route (ta liste du 17 octobre)

1. Peaufiner la liste des auteurs, des œuvres, etc.
2. Ajouter un peu d'illustration cool dans l'ensemble
3. Apprendre à mettre en ligne, avec un log
4. Fonction sociale, comparaison avec d'autres
5. Récupérer toutes ses données, et envoyer une requête à son IA pour avoir des analyses
6. Systèmes de recommandation
7. Peaufiner les fonctionnalités au maximum
8. Petits gifs de tutoriel
9. Reprendre les wordings
10. Compléter les « cartes » avec des éléments plus graphiques, des data viz

Objectif final : réunir les quatre sites en un seul journal culturel.
