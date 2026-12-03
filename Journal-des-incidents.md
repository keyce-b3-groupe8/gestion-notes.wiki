# Journal des incidents

Chaque incident suit le même format : **constat**, **diagnostic** (commandes utilisées), **correction**, **suivi**.

---

## Incident 1 — La v1.0.0 plante sur un fichier enregistré par Excel

- **Date** : 03/12/2026 — **Signalé par** : Cabrel (test avec un fichier enregistré par Excel) — **Issue** : #44 — **Traité par** : Cabrel (hotfix), relu par Ahmadou

**Constat.** Un fichier de notes enregistré depuis Excel au format « CSV UTF-8 » fait planter la v1.0.0 :

```text
ValueError: could not convert string to float: 'notes sur 20'
```

**Diagnostic.**

```bash
xxd notes_excel.csv | head -1         # 00000000: efbb bf23 206e 6f6d ...  → les octets EF BB BF = BOM
git log -L '/def lire_csv/,+12:gestion_notes/lecture.py' --oneline   # la lecture n'a jamais géré le BOM
```

Excel ajoute un BOM (`﻿`) au début du fichier. La première ligne `# nom;...` ne commence donc plus par `#`, elle est lue comme un étudiant et sa « note » `notes sur 20` ne se convertit pas en nombre.

**Correction** (bug en production → branche `hotfix` depuis `main`) :

```bash
git switch main && git pull
git switch -c hotfix/1.0.1
# 1. test qui reproduit le bug (il échoue)        test(lecture): fichier CSV enregistré par Excel (UTF-8 avec BOM)
# 2. encoding="utf-8-sig" dans lire_csv()         fix(lecture): accepter les fichiers UTF-8 avec BOM
# 3. version 1.0.1 (pyproject.toml, __init__.py)  chore(release): version 1.0.1
git push -u origin hotfix/1.0.1
gh pr create --base main --title "fix(lecture): fichiers CSV enregistrés par Excel (v1.0.1)"
# après approbation et fusion :
git switch main && git pull
git tag -a v1.0.1 -m "Version 1.0.1 : fichiers CSV d'Excel"
git push origin v1.0.1                # → release v1.0.1 + site mis à jour automatiquement
gh pr create --base develop --head hotfix/1.0.1 --title "chore: report du hotfix 1.0.1 dans develop"
```

**Suivi.** Test de non-régression `test_lecture_utf8_avec_bom` ajouté (38 tests au total). Hotfix : PR #49 fusionnée dans `main`, tag `v1.0.1` publié avec ses deux fichiers, correctif reporté dans `develop` par la PR #52 (issue #44 fermée). Le site a été reconstruit à la main sur `main` : le déclenchement automatique échoue sur `develop`, dette tracée dans l'issue #50.

---

## Incident 2 — <titre, à remplir quand l'enseignant le déclenche>

- **Date** : — **Signalé par** : — **Issue** : # — **Traité par** :

**Constat.**

**Diagnostic.**

```bash
# commandes réellement utilisées
```

**Correction.**

**Suivi.**

---

## Procédures prêtes (pour réagir vite)

**Un commit a disparu** (reset, rebase raté, branche supprimée) :

```bash
git reflog                               # retrouver l'empreinte avant l'erreur, ex. HEAD@{3}
git branch recuperation <empreinte>      # ou : git switch -c recuperation HEAD@{3}
# branche supprimée sur GitHub : bouton « Restore branch » dans la PR fusionnée
```

**Quelqu'un a fait un force-push sur une branche partagée** : celui qui a encore l'ancien état (`git reflog`, ou `origin/<branche>@{1}`) recrée une branche à partir de cet état et ouvre une PR. Le ruleset interdit déjà le force-push sur `main` et `develop`.

**Annuler un commit déjà poussé** (sans réécrire l'historique) :

```bash
git revert <empreinte>                   # message : revert: <sujet du commit annulé>
git revert -m 1 <empreinte-du-merge>     # pour annuler une PR fusionnée
```

**Un secret a été poussé** : le révoquer **immédiatement** chez le fournisseur (il est déjà compromis), puis le retirer du code dans une PR. Réécrire l'historique ne suffit pas : forks, caches et clones l'ont déjà.

**Retrouver quand une ligne a été modifiée** :

```bash
git blame -L 10,12 gestion_notes/classement.py
git log -L '/def classer/,+12:gestion_notes/classement.py'
git log -S "reverse=True" --oneline       # commits qui ont ajouté ou retiré ce texte
```

**Retrouver le commit qui a introduit un bug** :

```bash
git bisect start <commit-cassé> <commit-sain>
git bisect run python -m pytest -q ../test_hors_depot.py
git bisect reset
```
