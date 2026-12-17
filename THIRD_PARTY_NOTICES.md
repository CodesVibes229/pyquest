# Composants tiers

Le dossier `py/` contient, sans modification, les fichiers de **Pyodide 0.26.4** :

- **Pyodide** : Mozilla Public License 2.0. Source et licence : https://github.com/pyodide/pyodide (fichier LICENSE).
- **CPython** (interpréteur et bibliothèque standard inclus dans Pyodide) : Python Software Foundation License. https://docs.python.org/3/license.html

Deux fichiers ont seulement été renommés ou compressés pour l'hébergement :

- `python_stdlib.wasm` est le fichier `python_stdlib.zip` de Pyodide, renommé ;
- `pyodide.asm.gz.wasm` est `pyodide.asm.wasm` compressé avec gzip.

Le reste du dépôt (le jeu) est sous licence MIT : voir `LICENSE`.
