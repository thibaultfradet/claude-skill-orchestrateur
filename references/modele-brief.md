# Le squelette d'un brief

Un brief par sous-session, rangé dans le dépôt (par exemple `orchestration/briefs/03-<sujet>.md`) et commité avant le lancement. Plus tu tranches d'avance dans la section 3, moins la sous-session pose de questions.

```
# Brief — Session N : <le sujet>

Écrit le <date> par l'orchestrateur. Tu es la session N sur <total>.
Avant toi : <ce qui est fini, et ce que tu peux réutiliser>.
En même temps que toi : <les autres sessions et leurs dossiers>.
Modèle, effort ; sous-agents permis (et un modèle plus fort pour <partie>, si accordé).
Dossier : <ton dossier> (ou ta branche).

## 0. Avant tout : noter au fur et à mesure
(recopié de bloc-commun.md)

## 1. Le contexte
Ce que tu fabriques, pour qui, en une ou deux phrases.
Lis, dans cet ordre : <1. la description du sujet ; 2. la notice du projet ;
3. les fichiers utiles, avec les sections à lire ; 4. un exemple d'une session précédente>.

## 2. L'intention
Ce que veut l'utilisateur (ou celui qui a conçu le sujet), tel quel.
Ce qu'il ne faut pas copier ou faire.

## 3. Ce que l'orchestrateur a déjà tranché pour toi
Une ligne par décision prise d'avance : périmètre, choix techniques, noms,
formats, interdits, ce qui reste à proposer (et sous quelle forme : images
de référence, deux options côte à côte…).

## 4. Le livrable
1. <l'outil ou le code, relançable par une commande>
2. <la notice README.md : comment refaire ou continuer>
3. <les tests ou les preuves>
4. …

## 5. Les étapes d'accord
- Étape A — <quoi> : envoie-moi <quoi>. Attends <mon accord / la réponse de l'utilisateur>.
- Étape B — …
- Étape C — le résultat, avec ses preuves.

## 6. Les règles communes
(le reste de bloc-commun.md, puis les règles propres au projet)
```

## Les bonnes habitudes

- Une décision que l'utilisateur a prise ailleurs est recopiée dans le brief, avec sa date : la sous-session ne la redemandera pas.
- Les nombres et les seuils sont écrits (durées, tailles, pourcentages, zones), pas « assez » ou « pas trop ».
- Ce qui touche un fichier partagé est dit explicitement : permis, interdit, ou « demande ».
- Le message de lancement rappelle « note au fur et à mesure » (voir `messages-types.md`).
