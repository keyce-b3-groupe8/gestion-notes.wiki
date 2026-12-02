# Cette page fait le bilan honnête de la pré-revue automatique des pull requests : ce qui a marché, ce qui a cassé, pourquoi, et ce qu'on en retient. Elle s'appuie sur les journaux des runs GitHub Actions, pas sur des souvenirs.

---

## 1. Ce que fait l'automatisation

À chaque pull request vers `develop`, le workflow `.github/workflows/pre-revue-ia.yml` :

1. lit le diff de la PR via l'API GitHub ;
2. l'envoie à un modèle de langage avec une consigne de relecture en trois parties (résumé, points à vérifier, règles du dépôt) ;
3. publie l'avis en commentaire, ou met à jour le commentaire existant (repéré par un marqueur HTML caché).

Trois choix de conception, faits dès le départ :

- **L'avis est indicatif.** Le script ne fait jamais échouer la CI. La relecture humaine reste obligatoire.
- **Un seul commentaire par PR**, mis à jour à chaque push, pour ne pas inonder la conversation.
- **Pas de pré-revue pour les PR venant d'un fork**, qui n'ont accès ni au jeton en écriture ni aux secrets.

---

## 2. Chronologie de la panne

| Heure | Événement | Ce qu'on voyait |
|---|---|---|
| 1/12, 13 h 51 | Premier commit : appel à **GitHub Models** (`openai/gpt-4o-mini`) | — |
| 1/12, 17 h 11 | Premier run du workflow | Job vert, **aucun commentaire publié** |
| 2/12, 06 h 02 | Commit « préciser l'étape en échec », puis nouveau run | Vert, toujours rien. Journal : `Expecting value: line 1 column 1 (char 0)` |
| 2/12, 18 h 36 | Correctif de diagnostic : afficher l'étape et la réponse reçue | — |
| 2/12, 16 h 45 → 19 h 11 | **Plus aucun run GitHub Actions sur tout le dépôt** | Toutes les PR bloquées, « Checks 0 » |
| 2/12, 19 h 26 | Run relancé à la main par l'admin | Journal : `(appel au modèle) : GitHub Models : réponse qui n'est pas du JSON : 'OK\r '` |
| 2/12, 20 h 21 | Correctif « garder le POST en cas de redirection » | — |
| 2/12, 20 h 22 | Run suivant | Aucune redirection. `HTTP 200, text/plain` : l'API répond « OK » directement. **Hypothèse réfutée.** |
| 2/12, 20 h 58 | Passage à l'**API Gemini** (`gemini-2.5-flash`), secret `GEMINI_API_KEY`, 3 essais sur 429/503 | **Commentaire publié 35 secondes après le push**, dès le premier essai |
| 2/12, 21 h 05 | PR #31 fusionnée dans `develop` | — |

Durée totale : environ **28 heures** entre le premier run et le premier avis publié. Pendant tout ce temps, le job affichait une coche verte.

---

## 3. Diagnostic

### Ce qu'on sait

- **Le workflow était correct.** Le journal du job affichait les permissions du jeton : `Contents: read`, `Metadata: read`, `Models: read`, `PullRequests: write`.
- **La requête arrivait bien à destination.** Après instrumentation, l'URL finale était `https://models.github.ai/inference/chat/completions`, sans redirection.
- **L'API répondait mal.** Statut `200`, type `text/plain`, corps `OK`. Un succès HTTP, mais sans le moindre avis.
- **Ce n'était pas notre code.** La même requête, envoyée à Gemini avec le même format, a fonctionné du premier coup.
- **Aucun réglage à activer.** L'admin n'a trouvé aucune option « Models » dans les paramètres de l'organisation.

### Ce qu'on ne sait pas

**La cause exacte du « OK » renvoyé par GitHub Models reste inconnue.** On ne peut pas l'affirmer sans accès aux journaux de GitHub. La piste la plus probable : le service n'est pas réellement disponible pour notre organisation, et il le signale mal (un 200 au lieu d'un 401 ou 403 explicite). Ce n'est qu'une hypothèse.

### Pourquoi le diagnostic a pris si longtemps

1. **La panne était silencieuse.** Le `try/except` qui protégeait la CI attrapait l'erreur et la transformait en simple avertissement. Job vert, aucun commentaire : rien n'attirait l'œil.
2. **Le message d'erreur ne disait rien d'utile.** `Expecting value: line 1 column 1 (char 0)` indique qu'on a reçu autre chose que du JSON, mais ni où, ni quoi.
3. **Un commit annonçait un correctif qu'il ne faisait pas.** « préciser l'étape en échec » ne changeait pas le message affiché. La relecture s'est fiée au titre du commit.
4. **Une hypothèse a été testée avant d'avoir des preuves.** La piste de la redirection était plausible (elle reproduisait exactement le « OK » sur un faux serveur), mais un seul run instrumenté de plus l'aurait écartée sans écrire de code.
5. **Une panne de GitHub Actions s'est ajoutée par-dessus.** Pendant près de trois heures, aucun push ne déclenchait de run. Impossible de tester quoi que ce soit.

---

## 4. Critique : ce qui va, ce qui ne va pas

### Ce qui fonctionne bien

- **Le principe « non bloquant » est bon.** Une IA en panne ne doit jamais empêcher l'équipe de fusionner. Ce choix nous a protégés pendant 28 heures.
- **Les avis sont pertinents.** Sur la #31, le modèle a relevé que la fonction `publier()` n'avait pas de test. C'est vrai. Sur la #36, il n'a signalé aucun bug, comme la relecture humaine.
- **Le commentaire unique, mis à jour à chaque push,** garde les PR lisibles.
- **Les nouvelles tentatives** (sur 429 et 503) rendent le système plus robuste face à un service saturé, sans relancer inutilement quand la clé est refusée.

### Ce qui ne va pas

**« Non bloquant » est devenu « invisible ».** C'est la principale critique. Une erreur qu'on ne voit pas, c'est une erreur qu'on ne corrige pas. Le correctif actuel écrit l'erreur dans le résumé du job, mais il faut encore aller l'ouvrir. Une panne mérite d'être visible sur la PR elle-même.

**Les tests ne couvraient pas l'essentiel.** Au départ, seules `tronquer()` et `construire_commentaire()` étaient testées, pas l'échange avec l'API. Les tests avec un faux serveur (réponses 503, 429, 401 et réponses non JSON) n'ont été ajoutés qu'après la panne.

**Le modèle ne voit que le diff.** La troisième partie de la consigne lui demande de vérifier les messages Conventional Commits, mais il ne les reçoit pas. Sur la #36, il l'a d'ailleurs écrit lui-même : « Le message du commit n'est pas visible dans le diff ». Cette partie de la consigne ne sert donc à rien en l'état.

**On dépend maintenant d'un service externe.** Passer à Gemini a réglé la panne, mais introduit :
- **une clé secrète** à protéger et à renouveler ;
- **des quotas** : au-delà de la limite gratuite, l'API refuse les requêtes (HTTP 429) ;
- **un envoi du code à Google.** Pour un projet étudiant, c'est acceptable. Pour un projet avec du code confidentiel, ce serait une vraie question.

**L'IA reste faillible.** Un modèle de langage peut affirmer avec aplomb quelque chose de faux. L'avis est utile pour attirer l'attention, jamais pour décider à la place d'un relecteur.

---

## 5. Leçons retenues

1. **Une erreur avalée doit rester visible.** Ne jamais transformer une panne en succès silencieux.
2. **Mesurer avant de corriger.** Afficher ce qu'on reçoit vraiment (statut, type, URL, extrait) avant de formuler une hypothèse.
3. **Un titre de commit n'est pas une preuve.** En relecture, on vérifie que le diff fait ce que le titre annonce.
4. **Tester le contrat avec l'extérieur,** pas seulement les petites fonctions : un faux serveur suffit, sans réseau.
5. **Avoir un plan B.** Le format OpenAI étant standard, changer de fournisseur n'a demandé que quelques lignes.

---

## 6. Prochaines améliorations

| Priorité | Amélioration | Pourquoi |
|---|---|---|
| Haute | Publier un court commentaire « pré-revue indisponible : raison » quand l'appel échoue | Rendre la panne visible sur la PR |
| Haute | Ajouter un test pour `publier()` (création et mise à jour du commentaire) | Relevé par le modèle lui-même sur la #31 |
| Moyenne | Envoyer aussi les messages de commit au modèle, ou retirer la partie « Règles du dépôt » | Le modèle ne peut pas vérifier ce qu'il ne voit pas |
| Moyenne | Mettre le modèle et l'adresse de l'API dans des variables du dépôt | Changer de modèle sans toucher au code |
| Basse | Suivre la consommation du quota Gemini | Anticiper les erreurs 429 |

---

## 7. Transparence sur l'usage de l'IA

Comme le demande le CONTRIBUTING : le workflow, le script et les correctifs ont été écrits avec l'aide de Claude (Anthropic). L'hypothèse de la redirection, réfutée par la suite, venait aussi de cette aide. Cette page a été rédigée avec son aide, à partir des journaux réels des runs. 
---

*Auteur : Ryan (WebCod98), porteur de l'issue #16 et de la PR #31. Heures de Paris (UTC+1), 1er et 2 décembre 2026.*