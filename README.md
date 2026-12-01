# 💪 Suivi Muscu

Application web de suivi de musculation (programmes, journal de séance, chrono de repos, progression).
100 % statique : HTML/CSS/JS sans dépendance, données stockées dans le navigateur (localStorage).

## Lancer l'application

- **En ligne** : https://bonnaudclement.github.io/suivi-muscu/
- **En local** : ouvrir `index.html` dans un navigateur, ou lancer `python3 -m http.server` dans ce dossier puis aller sur http://localhost:8000
- **Sur téléphone** : ouvrir le lien puis « Ajouter à l'écran d'accueil » → l'appli s'ouvre en plein écran et marche hors ligne.

## Fonctionnalités

- **Programmes** : programmes → séances → exercices (séries, reps ou fourchette « 8-10 », charge, repos, RPE, consigne). Dupliquer, réordonner, bibliothèque d'exercices personnalisable.
- **Séance** : démarrage depuis un programme ou séance libre, saisie kg / reps / RPE, validation d'une série d'un tap, chrono de repos automatique (bip + vibration), affichage de la perf précédente, séance en cours conservée si l'appli est fermée.
- **Historique** : toutes les séances, durée, tonnage, records battus.
- **Progression** : 1RM estimé, charge max, volume par séance, records par nombre de reps, séances par semaine.

## Règles métier

- **1RM estimé (Epley)** : `charge × (1 + reps / 30)`, reps plafonnées à 12 pour rester fiable.
- **Volume (tonnage)** : `Σ charge × reps` des séries validées.
- **Double progression** : si toutes les séries à la charge max ont atteint le haut de la fourchette de reps à la séance précédente → la charge proposée augmente de l'incrément (2,5 kg par défaut, réglable). Sinon, même charge et on vise plus de reps.
- **Records** : charge max, 1RM estimé et volume par exercice, détectés à la fin de chaque séance.

## Données

Les données restent sur l'appareil. Réglages ⚙️ → **Exporter** pour sauvegarder un fichier `.json`, **Importer** pour le restaurer ou changer d'appareil.

## Structure

```
index.html     application complète (UI + logique)
sw.js          service worker (hors ligne)
manifest.json  installation sur l'écran d'accueil
icon.svg       icône
```
