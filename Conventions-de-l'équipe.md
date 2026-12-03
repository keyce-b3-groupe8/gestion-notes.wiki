# Conventions de l'équipe

Ces règles ont été décidées dans les Discussions et sont détaillées dans `CONTRIBUTING.md`.

## Branches (GitFlow)

| Branche | Depuis | Vers | Exemple |
|---|---|---|---|
| `feature/<n°>-<sujet>` | develop | develop | `feature/3-moyenne-ponderee` |
| `fix/<n°>-<sujet>` | develop | develop | `fix/2-ex-aequo` |
| `release/<x.y.z>` | develop | main, puis develop | `release/1.0.0` |
| `hotfix/<x.y.z>` | main | main, puis develop | `hotfix/1.0.1` |

`main` et `develop` sont protégées par un ruleset : pull request obligatoire, 1 approbation, checks `tests` et `commits` exigés, force-push et suppression interdits.

## Messages de commit

Conventional Commits : `<type>(<portée>): <description>`. Exemples tirés de notre historique :

```text
feat(notes): moyenne pondérée par des coefficients
fix(classement): rétablir l'ordre alphabétique des ex aequo
test(lecture): fichier CSV enregistré par Excel (UTF-8 avec BOM)
ci(release): publier une release GitHub à chaque tag v*
chore(release): version 1.0.0
```

## Revue de code

| Auteur | Relecteur par défaut |
|---|---|
| M1 (Ahmadou) | M2 (Franck) |
| M2 (Franck) | M6 (Georges-Roland) |
| M3 (Cabrel) | M7 (Bradley) |
| M4 (Geofred) | M5 (Ryan) |
| M5 (Ryan) | M3 (Cabrel) |
| M6 (Georges-Roland) | M4 (Geofred) |
| M7 (Bradley) | M1 (Ahmadou) |

Le relecteur commente vraiment (question, suggestion, vérification des tests). Fusion par **merge commit** uniquement, branche supprimée ensuite.

## Avant d'ouvrir une pull request

```bash
git fetch origin
git rebase -i origin/develop       # fusionner les commits wip/typo (squash/fixup), résoudre les conflits
pytest && ruff check .
git push --force-with-lease        # seulement sur SA branche, après un rebase
gh pr create --base develop --fill # « Closes #n » dans la description
```

## Hooks partagés

`git config core.hooksPath .githooks` (une fois par clone) : `commit-msg` vérifie le format, `pre-commit` refuse `.env`, clés privées et fichiers de plus de 5 Mo. La CI refait la vérification des messages, car `--no-verify` contourne les hooks.

## Versions (SemVer)

`MAJEUR.MINEUR.CORRECTIF`. Tag annoté sur `main` : `git tag -a v1.0.0 -m "Version 1.0.0"` puis `git push origin v1.0.0`. Le tag déclenche la release et la mise à jour du site.
