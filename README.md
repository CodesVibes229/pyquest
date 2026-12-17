<div align="center">

# 🐍 PyQuest — l'aventure de Bit

**Apprends Python en jouant.** Tu tapes le code, Bit l'exécute en direct.

### [▶ Jouer maintenant](https://CodesVibes229.github.io/pyquest/)

Gratuit · en français · aucune installation · fonctionne aussi sur téléphone

![Bit traverse un couloir de lasers grâce à une boucle for](assets/demo.gif)

</div>

---

## Le principe

Bit est perdu loin de chez lui et doit traverser 22 mondes : temple du désert, grotte aux cristaux, port, château, Lune, base polaire, cyberespace… Il a son ordinateur portable, mais c'est **toi** qui écris le code. Chaque ligne de Python que tu tapes, Bit l'exécute : il marche, saute, parle, ouvre des coffres, prend le train ou décolle en fusée.

Le code est exécuté par un **vrai interpréteur Python** (CPython compilé en WebAssembly avec [Pyodide](https://pyodide.org)) : tu apprends la vraie syntaxe et tu vois les vraies erreurs, expliquées en français.

## Ce qu'il contient

- **22 niveaux, du débutant à l'expert**, débloqués un par un
  - **Débutant** : méthodes, `print`, variables, calculs, chaînes de caractères, f-strings, `if / elif / else`, boucle `for`
  - **Intermédiaire** : `while`, listes, fonctions, dictionnaires, compréhensions de liste, `try / except`
  - **Avancé** : classes, récursivité, générateurs, décorateurs, `with`
  - **Expert** : parcours en largeur (labyrinthe), analyse de logs SSH avec `re` et `Counter`, déchiffrement XOR
- **Une leçon courte, des indices progressifs et une solution** pour chaque niveau
- **Une ligne en cours surlignée** : pendant que Bit agit, la ligne de code responsable s'allume
- **Des tests sur plusieurs situations aléatoires** : il faut une vraie logique, pas une réponse recopiée
- **Des étoiles** ⭐ (réussir, sans aide, avec un code concis) et un **code de sauvegarde**
- **Une barre de touches pour coder sur téléphone** : `( ) : " [ ] =`…

| En jeu | Victoire |
|---|---|
| ![Écran de jeu](assets/capture-jeu.png) | ![Victoire](assets/capture-victoire.png) |

## Lancer le jeu en local

```bash
git clone https://github.com/CodesVibes229/pyquest.git
cd pyquest
python3 -m http.server 8000
# puis ouvre http://localhost:8000
```

Au premier lancement, le navigateur télécharge l'interpréteur Python (environ 6,5 Mo, compressé). Il le garde ensuite en cache.

### Organisation

- `index.html` : tout le jeu (niveaux, moteur de vérification en Python, scènes, interface)
- `py/` : l'interpréteur Pyodide 0.26.4. `pyodide.asm.gz.wasm` est la version compressée que le jeu télécharge en priorité, et `python_stdlib.wasm` est la bibliothèque standard de Python (une archive zip renommée).

## Contribuer

Nouveaux niveaux, corrections, traduction : voir [CONTRIBUTING.md](CONTRIBUTING.md). Si le jeu t'a aidé, **laisse une ⭐** au dépôt.

## Voir aussi

- [SQLQuest](https://github.com/CodesVibes229/sqlquest) : le même principe pour apprendre SQL

## Licence
Harold ATCHEKPE

[MIT](LICENSE) pour le code du jeu. Pyodide est distribué sous licence MPL-2.0 et CPython sous licence PSF : voir [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

---

<details>
<summary>🇬🇧 English</summary>

**PyQuest** is a free, browser-based game to learn Python. You type real Python; Bit, a stick figure with a laptop, runs it live (Pyodide / WebAssembly) and travels through 22 worlds, from `print()` to generators, decorators, BFS and XOR decryption. It includes lessons, hints, line-by-line highlighting, stars and save codes. The interface is in French; English translation contributions are welcome.

</details>
