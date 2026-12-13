# Comment l'IA générative est-elle devenue un outil ordinaire du récit d'extrême droite ?

Enquête d'hyperinvestigation de Jade Bourdin Guedet Manzela, Lauryne Marchandise et Cécile Riotte, BUT INO3A, IUT Bordeaux Montaigne, décembre 2026.

Site : https://harlinx.github.io/enquete-ia-extreme-droite/

## Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `index.html` | Le site : structure, textes, corpus, scripts et images intégrées. |
| `vigie.css` | La feuille de style du site (interface « Vigie » et contenu des fenêtres). |
| `corpus.csv` | Le corpus en données ouvertes : une ligne par pièce, séparateur point-virgule, encodage UTF-8. Les liens des comptes de particuliers n'y figurent pas. |
| `README.md` | Ce fichier. |

`index.html` et `vigie.css` doivent rester dans le même dossier. Le site s'ouvre sans serveur.

## Organisation du site

Le site simule l'ordinateur d'une journaliste (« Vigie », système inventé pour l'enquête). Chaque icône du bureau ouvre une partie du travail :

- **Messagerie · Enquête interactive** : la démarche rejouée en trois dossiers (le couple du 17 octobre, la femme du Franprix, la campagne de Sarah Knafo), avec Inès, rédactrice en chef fictive.
- **Navigateur Orbite** : les sources du corpus et les reconstitutions des pages consultées, avec le lien vers la page d'origine ou son archive.
- **L'enquête** : le texte complet de la production d'enquête, en lecture linéaire.
- **Les coulisses** : démarche, étapes, choix de méthode et choix éthiques, usage d'une IA conversationnelle, difficultés, limites, et ce qui est établi, probable, possible ou inconnu.
- **Corpus** : un explorateur de fichiers, avec un dossier par cas et un fichier par pièce. Les fichiers sont nommés selon la convention `P` + numéro, type, source, date et extension (`.png` capture, `.url` lien, `.txt` fiche sans lien public), par exemple `P16_post-x_bobstroudsnr_2026-10-19_1320.png`. Le volet « Propriétés » affiche les métadonnées de chaque pièce, et l'export CSV est disponible.
- **Matrice de preuve** : chaque conclusion, son niveau de certitude, les pièces qui la soutiennent et ce qui manque.
- **Chronologie** : toutes les pièces datées, dans l'ordre ; les 48 heures clés sont datées à la minute.
- **Documentation** : README, dictionnaire des champs, numérotation, provenance et transformations des images, versions.
- **Photos des preuves** : toutes les captures, avec leur numéro de pièce et la transformation appliquée.
- **Carnet** : les pièces ouvertes pendant le jeu.
- **mentions-legales.txt** : les mentions légales.
- **Corbeille** : les numéros 32 à 44, retirés lors du tri.

Le bureau a aussi un menu clic droit (affichage, tri, fond d'écran, propriétés de Vigie), des aperçus des fenêtres au survol de la barre des tâches et un panneau Wi-Fi avec des réseaux fictifs.

**Accès direct** : depuis l'écran de verrouillage, l'animation de démarrage ou le menu démarrer, tout le contenu s'affiche sur une seule page, sans simulation, lisible au clavier et par les lecteurs d'écran.

## Corpus

Chaque pièce porte un numéro unique et stable. Les numéros 32 à 44 correspondent à des pièces retirées lors du tri final ; ils ne sont pas réattribués.

Champs de `corpus.csv` (décrits dans la page « Documentation » du site) : `N°`, `Titre`, `Type`, `Cas`, `Date`, `Rôle`, `Valeur probante`, `Source / archive`, `Accès`.

Les comptes de particuliers sont anonymisés (comptes A, B, C, E, F, G) : leurs liens sont conservés dans le corpus de travail du groupe et dans une annexe confidentielle remise à l'enseignant, et ne sont pas publiés. Le visage de la femme du Franprix est flouté.

## Versions

Site en plusieurs pages, puis récit continu, puis enquête interactive avec Inès, puis simulation d'ordinateur « Vigie ». Le contenu de l'enquête est resté le même ; seules la présentation et la navigation ont changé. Chaque modification est enregistrée dans l'historique des commits de ce dépôt.

Le logo, les icônes, le fond d'écran, les curseurs et les sons de Vigie sont des créations originales (les sons sont synthétisés par le navigateur) ; ils ne reprennent aucun élément d'un système d'exploitation existant. Les sons se coupent avec le bouton haut-parleur de la barre des tâches.
