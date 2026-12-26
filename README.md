# HowDrawComics (Atelier BD)

**Du premier trait à la première planche encrée, en 56 jours : une leçon par jour, environ une demi-heure, sur papier.**

**[Ouvrir l'application](https://aminebousmah.github.io/HowDrawComics/)**

Une application web installable pour apprendre à dessiner en vue de faire de la bande dessinée. Le téléphone explique et chronomètre, le dessin se fait au crayon. Elle est écrite en JavaScript pur, sans dépendance, sans compte et sans serveur.

![JavaScript](https://img.shields.io/badge/JavaScript-sans%20framework-F7DF1E?logo=javascript&logoColor=black)
![Dépendances](https://img.shields.io/badge/d%C3%A9pendances-0-brightgreen)
![PWA](https://img.shields.io/badge/PWA-installable-5A0FC8?logo=pwa&logoColor=white)
[![Publication](https://github.com/Aminebousmah/HowDrawComics/actions/workflows/pages.yml/badge.svg)](https://github.com/Aminebousmah/HowDrawComics/actions/workflows/pages.yml)

![Accueil, parcours et première leçon](docs/apercu.png)

## Le programme

| Semaine | Thème | On y apprend |
|---:|---|---|
| 1 | **Le trait** | Lignes, courbes, ellipses, hachures, observation |
| 2 | **Volumes et perspective** | Cubes, cylindres, un et deux points de fuite, ombres |
| 3 | **Visages et émotions** | Construire et tourner une tête, six émotions de base |
| 4 | **Le corps en mouvement** | Ligne d'action, proportions, mains, raccourci |
| 5 | **Créer ses personnages** | Silhouette, langage des formes, fiche de personnage |
| 6 | **Les décors** | Intérieurs, rues, nature, personnages à la bonne échelle |
| 7 | **Raconter en cases** | Cadrages, mise en page, bulles, rythme, storyboard |
| 8 | **Ta première planche** | Scénario, crayonné, lettrage, encrage |

Chaque semaine se termine par un **bilan** qui met la semaine en pratique, le plus souvent sous forme de strip. On fait donc de la BD dès le septième jour, et la dernière leçon fait ressortir le dessin du premier jour pour comparer.

## Une séance

1. **Échauffement, 5 minutes.** Un exercice tiré le plus souvent d'une semaine précédente, pour entretenir l'acquis.
2. **Le concept.** Une seule idée, un schéma, et à quoi elle sert en BD.
3. **Exercices chronométrés.** 171 au total. Le minuteur garde l'écran allumé, sonne, vibre et coche l'exercice.
4. **Auto-évaluation.** Trois critères concrets, une étoile par critère réussi.
5. **Carnet.** Une note sur ce qui a été difficile.

Les leçons se débloquent dans l'ordre. Une **séance libre** de révision, différente d'un jour à l'autre, compte aussi pour la série de jours.

## Comment c'est construit

- **Le contenu est dans le code.** Les 56 leçons sont dans le tableau `U` de `app/app.js`. Ajouter ou corriger une leçon revient à modifier une entrée.
- **Les 24 schémas sont en SVG**, écrits à la main dans le même fichier. Ils restent nets à toutes les tailles et suivent le thème clair ou sombre.
- **Hors ligne.** Un Service Worker met l'application en cache dès la première visite. En ligne, la version la plus récente passe toujours en premier.
- **Sauvegarde qui fusionne.** La progression vit dans le navigateur. L'export produit un fichier JSON, et l'import complète la progression de l'autre appareil sans rien écraser.

## Changer d'appareil

**Carnet → Exporter ma progression**, puis **Importer un fichier** sur l'autre appareil.

## Lancer en local

```bash
git clone https://github.com/Aminebousmah/HowDrawComics.git
cd HowDrawComics
python -m http.server 8080 --directory app     # http://localhost:8080
```

Rien à installer ni à compiler. Chaque push sur `main` publie le dossier `app/` sur GitHub Pages.

Pour redessiner les icônes :

```bash
pip install pillow
python tools/icons.py
```

## Structure

```
app/
  index.html      page unique et barre de navigation
  app.js          leçons, schémas et toute la logique
  style.css       mise en page, thèmes clair et sombre
  sw.js           cache hors ligne
  icons/          icônes de l'application
tools/icons.py    dessine les icônes
.github/          publication sur GitHub Pages
```

## Limites

- **Personne ne corrige les dessins.** L'application ne voit pas la feuille : les étoiles reposent sur l'honnêteté de l'auto-évaluation. Pour un retour automatique sur le geste, voir [HowDrawaBox](https://github.com/Aminebousmah/HowDrawaBox).
- **Progression liée au navigateur.** Effacer ses données l'efface aussi, sauf si elle a été exportée.
- **Pas de tests automatisés**, et aucun suivi d'élèves : l'efficacité du programme en 56 jours n'a pas été mesurée.

Aucune licence n'est définie pour le moment : toute réutilisation requiert l'accord de l'auteur.
