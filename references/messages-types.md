# Les messages types

À adapter, mais garder le fond. Chaque message commence par une phrase qui dit de quoi il s'agit : la première ligne est souvent la seule vue d'un coup d'œil.

- **Lancement** (le `prompt` de `start_session`) :
  « Tu es la session N (<sujet>). Lis ton brief `<chemin>` en entier et suis-le. Crée ta `reprise.md` avant toute lecture et note au fur et à mesure ; tes sous-agents aussi. Au moindre doute, une question courte à moi, et tu attends. »

- **Relance après une coupure de la limite** (seulement après la remise à zéro) :
  « La limite est passée, reprends depuis ta reprise.md. »

- **Relance après un clear** :
  « Reprends depuis `<dossier>/reprise.md`, section <…>, puis ton brief `<chemin>`. Rappel : <les réponses récentes qui ne seraient pas encore dans la note>. »

- **Demande de clear** (vers 400 000 tokens) :
  « Ton contexte est à N tokens. Finis l'étape en cours sans en commencer de longue, complète ta `reprise.md` (de quoi reprendre sans la conversation), commite, et dis « prêt pour le clear ». Ne dépasse pas 450 000. »

- **Demande d'accord à l'utilisateur pour un clear** :
  « La session <nom> est à N tokens et prête pour le clear (tout est noté et commité). Je la vide et je la relance depuis sa note ? »

- **Consigne de pause** :
  « Finis l'étape en cours sans en commencer de longue, commite, complète ta `reprise.md`, écris « en pause jusqu'à <heure> », et dis « prêt pour la pause ». »

- **Transmettre une réponse de l'utilisateur** :
  « Réponse de l'utilisateur à <la question>, mot pour mot : « … ». <Ce que ça change, en une ligne.> »

- **Répondre soi-même à une question** :
  « <Q1> : (b). <La raison en une phrase.> <Q2> : … » — et la même ligne dans ton journal.

- **Accord sur une étape avec retouches** :
  « Étape B regardée : accord sur le fond. Retouches : 1. … 2. … Envoie-moi <quoi> une fois fait ; ensuite <la suite>, sans attendre / en attendant mon accord. »

- **Message à recoller pour reprendre l'orchestrateur après son clear** :
  « Tu es l'orchestrateur. Lis `<fichier de reprise>` en entier, en commençant par « État de l'orchestrateur », et reprends. »
