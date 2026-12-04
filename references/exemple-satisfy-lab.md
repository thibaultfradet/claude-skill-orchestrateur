# Exemple : les règles propres à un projet (Satisfy Lab, vidéos courtes)

Ce sont les règles ajoutées au bloc commun dans les briefs du projet Satisfy Lab (décembre 2026 : neuf idées de vidéos, une sous-session par idée). Elles ne s'appliquent pas ailleurs : elles montrent le niveau de détail qui évite les questions (des nombres, des zones, des interdits nommés, les modèles et la façon d'écrire). Dans un projet de code, la même section contiendrait par exemple : le style du code, les commandes de test, les dossiers interdits, la règle des branches et des pull requests, les secrets à ne jamais toucher.

## Les règles propres au Satisfy Lab

**Les réglages mesurés** (vidéos courtes verticales)
- La voix ou le texte démarre à 0 s. Jamais de logo ni de titre animé en ouverture.
- Raconter : environ 207 mots par minute, sans pause de plus de 0,9 s. Suspense : environ 134, avec des pauses.
- Un élément nouveau à l'image toutes les 1,5 à 2,8 s, plus serré à l'accroche.
- Fond sonore continu, 10 à 18 dB sous la voix. Volume : −14 LUFS, −1 dBTP.
- Sous-titres : un mot à la fois (ou 1 à 3), capitales blanches à contour noir, un seul mot coloré, dans la zone y 288–1248 d'une image de 1920 de haut.
- Promettre tôt, payer tard, finir sur le moment le plus fort. Retournement vers 75–85 % de la durée. La dernière phrase rejoint la première.
- Chaque vidéo se comprend seule : jamais de « partie 2 » dépendante.
- Les vidéos tutoient le spectateur.

**La sobriété** (un lot d'essai a été jugé « IA bâclée » sans une seule image générée)
- Des aplats, un fond uni, 1 à 4 textes à l'écran, un seul niveau de réalisme.
- Interdits : lueurs, néon, dégradés de gabarit, grain, vignette, confettis, podium, emojis à l'image, textes qui surgissent, tremblements, flashs, particules fines.
- Chaque effet ajouté « pour faire riche » rapproche du gabarit. Dans le doute, enlève.

**L'honnêteté et les règles**
- Aucun faux fait présenté comme vrai. Chaque chiffre, date ou légende a une source écrite dans `sources.md`. Un fait non sourcé est retiré. Un second agent cherche à contredire chaque fait retenu.
- Fiction : le mot « Fiction » dans la description. Jamais le ton d'un journal télévisé.
- Pas de politique, de religion, de personnes réelles, de marques moquées, de vulgarité, de gore.
- Appels : « commente », « propose » : oui. « Like pour la suite » : jamais.
- Ne copie aucune chaîne citée en inspiration : ni son nom, ni ses personnages, ni son look, ni ses titres.
- Ne touche jamais aux fichiers de la session qui publie chaque jour (`satisfy-lab/data/tournages.json`, `satisfy-lab/publication/`, `videos/lot-*`).

**Les modèles**
- Sous-sessions : Opus 5.5 en effort xhigh.
- Fable 5.2 (sous-agent `model: "fable"`) pour l'écriture (bible, scénarios, critique) et pour le dessin si les images ne sont pas au niveau après deux essais. On juge sur les images rendues.
- L'écriture passe par quatre temps : une bible, 10 idées, un critique qui classe, 3 scénarios écrits, critiqués, réécrits ; puis des tests faits par des lecteurs qui n'ont pas écrit (l'indice, compris sans le son, la boucle…).
