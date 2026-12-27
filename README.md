# Ascension

Carnet de musculation gamifié : séances façon Hevy (tableau de séries, minuteur de repos, suggestion de charge),
rangs de force par exercice, quêtes et défis du jour, avatar, village, résumé de séance partageable.
**Sans compte** : les données restent sur l'appareil.

**En ligne :** https://roaring-monstera-33669a.netlify.app/

## Pile technique

- HTML / CSS / JavaScript **vanilla** — aucun framework, aucune étape de build, aucune dépendance
- Données stockées en **localStorage** (pas de backend, pas de base de données)
- **PWA** installable (manifest + service worker)
- Polices **système** uniquement (rien n'est téléchargé, aucune licence de police)
- Aucune requête vers un service tiers : pas de CDN, pas de statistiques, pas de publicité

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | Toute la structure : accueil, Muscu, écran de séance, sélecteur d'exercice, premier lancement, Profil |
| `style.css` | Tous les styles (le thème « Bonsaï » est en fin de fichier) |
| `app.js` | Toute la logique : rangs, XP, quêtes, séance, programmes, rang de force, progression, import/export |
| `exercices.js` | Catalogue de 77 exercices (muscle, matériel, consigne de technique) |
| `manifest.json` | Configuration PWA |
| `sw.js` | Service worker (cache `ascension-v19`, network-first) |
| `avatar-pixel-0..4.png` | Les 5 stades de l'avatar (un par rang) |
| `icon-192.png`, `icon-512.png` | Icônes PWA |
| `icon-maskable-192.png`, `icon-maskable-512.png` | Icônes « maskable » (kaki bord à bord, le « A » reste dans la zone sûre) |

## Lancer en local

Depuis le dossier du projet :

```
python -m http.server 8000
```

Puis ouvrir http://localhost:8000. Laisser le terminal ouvert : si le serveur s'arrête, le service worker
sert l'ancien cache. Après une modification : Ctrl+Maj+R.

## Déploiement

Push sur la branche `main` → Netlify déploie automatiquement. À chaque modification d'un fichier précaché,
incrémenter `CACHE` dans `sw.js`.

## Course et Nutrition

Ces deux modules (suivi GPS avec Leaflet, recherche d'aliments avec Open Food Facts) ont été **retirés** de la
version publiée. Le code complet reste dans git : `git show archive-course-nutrition:app.js`.
Les anciennes données (`etat.course`, `etat.nutrition`) ne sont pas effacées du stockage.

## Structure des données (localStorage, clé `etat`)

```
etat = {
  xp, streak, bestStreak, lastActiveDate, dernierRang,
  poids, poidsDefini, objectif: "force" | "masse" | "forme",
  planning:    { jours: [1, 2, 3, 5], type: "split4" | "fullbody" },
  onboardingFait, derniereSauvegarde, notifRepos,
  history:     { "AAAA-MM-JJ": { presence } },
  muscu:       [ { id, nom, poids, reps, muscle, date } ],
  seances:     [ { date, duree, volume, series: [ { id, nom, muscle, poids, reps } ], records, montees, echauffements, muscles } ],
  notesExos:   { <idExo>: "note" },
  hydratation: { date, objectif, prises: [ { ml, heure } ] },
  quete:       { date, penalite, faite, objectifs: [ { cle, nom, cible, actuel } ] },
  defi:        { date, id, fait },
  badges:      { "<id>": true }
}
```

Autres clés : `seanceEnCours`, `reposExos`, `exosRecents`, `exosPerso`.
L'`id` d'un exercice est sa clé stable : ne jamais le changer.

## Rangs de force

Le rang d'un exercice compare ton 1RM estimé (formule d'Epley, jusqu'à 12 répétitions) à ton poids de corps.
Les seuils sont des ratios (1RM / poids de corps) recalculés à partir des ordres de grandeur publiés par Strength Level (hommes, ligne 80 kg, arrondis) : voir `STANDARDS_EXO` dans `app.js`. Ne pas recopier leurs tables.
Les exercices sans barème public ne sont pas classés. Ce sont des repères indicatifs.

## Historique

Sources perdues le 13/10/2026, reconstituées depuis le déploiement Netlify.
D'où ce dépôt Git. Ne plus jamais travailler sans.

## Licence

Tous droits réservés : voir `LICENSE`.
