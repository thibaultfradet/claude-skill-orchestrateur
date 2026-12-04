# Le modèle du fichier de reprise de l'orchestrateur

Un seul fichier, dans le dépôt (par exemple `orchestration/reprise.md`), commité après chaque événement. Il doit permettre à une session **vide** de reprendre ton rôle en cinq minutes. La section « État de l'orchestrateur » est en tête et se réécrit avant chaque clear ; le reste s'allonge.

```
# Orchestration : <le travail>

Écrit le <date> par la session « <nom> » (<id>). Après un clear, lis d'abord
« État de l'orchestrateur ».

## État de l'orchestrateur (<date>, <heure réelle>) — à lire en premier

Tu es la session « <nom> » (<id>), <modèle>, effort <…>. La ronde des 10 min
est une tâche CronCreate (« 3-59/10 * * * * », « sur chaque sous session ») :
elle disparaît au clear, recrée-la.

### Les sessions
| Sujet | Session | Id | État au <heure> |
|---|---|---|---|
| … | … | … | finie / en cours (étape) / attend l'utilisateur (quoi) |

### La suite
1. <ce que tu fais à la prochaine réponse de l'utilisateur>
2. <la prochaine vérification>
3. <le prochain lancement, et sa condition>

### Pièges connus
- …

### En attente de l'utilisateur (à lui rappeler, sans le presser)
- …

### Ton propre contexte
Vers 400 000 tokens : réécris cette section, commite, donne à l'utilisateur
le message à te recoller, puis demande-lui de te vider.

## 1. La demande de l'utilisateur
Ses mots, résumés, avec la date.

## 2. Ses décisions
| Sujet | Décision | Date |
|---|---|---|

## 3. Le rôle de l'orchestrateur
(rappel court ; le détail est dans le skill « orchestrateur »)

## 4. L'ordre et le suivi
| Ordre | Sujet | Dossier | Brief | État |
|---|---|---|---|---|

**Journal de l'orchestrateur**
- <date>, <heure> : <un événement, une décision, une réponse donnée et sa raison>.

## 5. Le bloc commun
(la version du projet de bloc-commun.md, avec ses contraintes remplies)

## 6. Les fiches des sujets
Une fiche par sujet : l'intention, les exemples, les critères d'acceptation.

## 7. Où chercher pour répondre à une question
| Question | Fichier |
|---|---|
```
