# Contribuer à PyQuest

Merci de vouloir aider ! Toute contribution est la bienvenue, même petite.

## Idées de contributions

- 🧩 **Un nouveau niveau** (par exemple les modules, la gestion de fichiers, les `lambda`, `zip` et `enumerate`)
- 🌍 **Une traduction en anglais**
- 🐞 **Signaler un bug, ou une consigne pas claire** : ouvre une *issue* avec une capture d'écran

## Ajouter un niveau

Les niveaux sont dans `index.html`, tableau `LEVELS`. Chaque niveau contient :

- `story`, `goals`, `lesson`, `example`, `starter`, `hints`, `solution` : les textes affichés ;
- `py` : du Python exécuté par le jeu, avec deux fonctions :
  - `setup(w, rng, i)` prépare la situation et renvoie les variables disponibles pour l'élève (`bit`, `porte`…) ;
  - `check(w, ns, src, i)` renvoie `(True, message)` si c'est réussi, sinon `(False, explication)` ;
- `n` : le nombre de situations aléatoires testées.

Ajoute aussi une ligne dans `WORLDS` pour choisir le décor et la fin du niveau.

## Tester

```bash
python3 -m http.server 8000
```

Ouvre `http://localhost:8000`, joue ton niveau, puis vérifie qu'un code faux est bien refusé avec un message clair.
