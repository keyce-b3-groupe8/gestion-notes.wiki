# Installation

Prérequis : **Python 3.10+** et **Git**.

## Utiliser la version publiée

Téléchargez le fichier `.whl` de la [dernière release](https://github.com/keyce-b3-groupe8/gestion-notes/releases/latest), puis :

```bash
pip install gestion_notes-1.0.1-py3-none-any.whl
python -m gestion_notes mes_notes.csv
```

## Installer pour développer

| Étape | Windows (PowerShell) | Linux / macOS |
|---|---|---|
| Cloner | `git clone https://github.com/keyce-b3-groupe8/gestion-notes.git` | idem |
| Environnement | `py -m venv .venv` | `python3 -m venv .venv` |
| Activer | `.venv\Scripts\Activate.ps1` (Git Bash : `source .venv/Scripts/activate`) | `source .venv/bin/activate` |
| Dépendances | `pip install -e ".[dev]"` | idem |
| Hooks | `git config core.hooksPath .githooks` | idem |
| Vérifier | `pytest` puis `ruff check .` | idem |

Problèmes fréquents :

- **PowerShell refuse l'activation** : `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.
- **`bash\r: No such file or directory` au commit (Windows)** : le hook a des fins de ligne Windows. Supprimez `.githooks/` puis `git checkout -- .githooks` (le `.gitattributes` force LF).
- **Linux : `ensurepip is not available`** : `sudo apt install python3-venv`.

## Format du fichier de notes

Une ligne par étudiant, séparateur `;`, le nom puis les notes sur 20. Les lignes commençant par `#` sont ignorées. Les fichiers enregistrés par Excel (UTF-8 avec BOM) sont acceptés depuis la v1.0.1.

```text
# nom;notes sur 20
Abena;12;14;13
Bella;14;12;13
```

## Options

```bash
python -m gestion_notes donnees/exemple.csv                  # classement + statistiques
python -m gestion_notes donnees/exemple.csv --tri nom        # affichage par nom
python -m gestion_notes donnees/exemple.csv --export c.csv   # export CSV
python -m gestion_notes donnees/exemple.csv --json c.json    # export JSON
```
