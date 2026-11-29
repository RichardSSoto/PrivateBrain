# Script de l'expérimentateur

[← Protocole expérimental](protocole-experimental.md) · [Accueil](../README.md)

> Ce script est lu **mot pour mot** pour tous les participants. Les phrases entre guillemets sont les consignes à dire. Les autres lignes sont des instructions pour l'expérimentateur.
>
> Ce document ne contient aucune donnée de participant.

---

## 1. Avant chaque session

- [ ] Ordinateur du participant branché sur secteur.
- [ ] PrivateBrain ouvert, Ollama démarré, modèle Top 1 sélectionné, aucune clé de fournisseur en ligne configurée.
- [ ] Chronomètre prêt. Grille d'observation ouverte (voir [grille-observation.md](grille-observation.md)).
- [ ] Code participant attribué (P01, P02…). Groupe de contrebalancement noté : groupe 1 ou groupe 2.
- [ ] Jeux X et Y préparés pour le groupe.
- [ ] Source de démonstration de T13 disponible.
- [ ] Formulaire de consentement signé ou confirmé électroniquement.

## 2. Accueil (3 min)

> « Merci de participer. Nous évaluons le logiciel PrivateBrain, pas vous. Il n'y a pas de bonne ou de mauvaise réponse. Vous pouvez arrêter à tout moment, sans justification. »

> « Vous saisirez vous-même vos identifiants dans la fenêtre de connexion. Je ne les verrai pas. Je regarderai ailleurs pendant la saisie. Dites-moi quand c'est terminé. »

> « Je vais chronométrer certaines tâches. Dites "terminé" quand vous avez fini, ou "je ne sais pas" si vous êtes bloqué. »

Vérifier : le consentement est signé. Si le participant demande à masquer une valeur à l'écran, respecter la demande.

## 3. Profil

Remettre le [questionnaire de profil](../questionnaires/01-profil.md). Ne pas commenter les réponses.

## 4. Mise en place (T1 à T4)

Remettre chaque fiche **une à une**. Lire la consigne de la fiche si le participant ne l'a pas lue à voix haute.

- Démarrer le chronomètre à la **première action** du participant après la lecture de la consigne.
- Arrêter le chronomètre à la première action ou réponse satisfaisant les critères.
- Pour T2, noter le temps d'installation et de synchronisation **séparément** de T5.

## 5. T5 (ordre selon le groupe)

- Groupe 1 : commencer par T5-A (navigateur, jeu X), puis T5-B (PrivateBrain, jeu Y).
- Groupe 2 : commencer par T5-B (PrivateBrain, jeu X), puis T5-A (navigateur, jeu Y).

Pour chaque question : noter « trouvé », « je ne sais pas », la réponse donnée, et le nombre de reformulations (maximum une par question).

## 6. Aides

Déclenchement : **60 secondes de blocage** sans progrès, puis à chaque nouveau blocage.

| Niveau | Quand | Phrase |
|---|---|---|
| 0 | aucune aide | — |
| 1 | indice général | « Regardez les options disponibles dans cet écran. » |
| 2 | indice fonctionnel | « Cette fonctionnalité se trouve dans le menu ou la page indiquée par la fiche. » (sans nommer le bouton exact) |
| 3 | démonstration directe | L'expérimentateur montre l'action, puis demande au participant de la refaire. |

Noter chaque aide dans la grille, avec son niveau et l'heure.

Une tâche réussie avec aide n'est **pas** comptée comme réussite autonome.

**Ne jamais** :
- indiquer la bonne réponse ;
- commenter la qualité de la réponse de PrivateBrain pendant la tâche ;
- taper à la place du participant ;
- dire « c'est facile », « c'est normal » ou toute autre formule qui oriente.

## 7. Réponses de référence (T6, T11, T12)

Après chaque réponse :

1. Demander : « Pouvons-nous vérifier cette réponse ensemble ? »
2. Consulter la source UQAM sur l'écran du participant (Moodle ou Mon Portail).
3. Relever la référence selon la [cle de reference](answer-key.md), sans noter les valeurs inutiles.
4. Attribuer le verdict : correcte, partielle ou incorrecte, avec le critère.
5. Noter la source consultée et l'heure.
6. Dire : « Suivante. »

Le participant ne donne **jamais** le verdict. S'il demande ce qu'on en pense, répondre : « L'équipe évalue les réponses à partir d'une grille commune. Merci de passer à la question suivante. »

## 8. T6 à T13

Suivre l'ordre des fiches. Pour T11 et T12, appliquer la procédure de la section 7 après chaque question ou message.

Pour T8 : indiquer l'ordre des modèles selon le groupe de contrebalancement. Ne pas indiquer lequel est le meilleur.

Pour T9 : pour chaque langue, indiquer la question à poser selon la table de l'[answer-key](answer-key.md).

Pour T13 : indiquer la date de dernière visite et le nom de l'espace de démonstration.

## 9. Questionnaires et entretien

- Remettre les questionnaires : [SUS](../questionnaires/02-sus.md), [fonctionnalités](../questionnaires/03-fonctionnalites.md), [confidentialité](../questionnaires/04-confidentialite.md).
- Demander l'accord pour l'enregistrement audio de l'entretien. Si refus, noter les réponses à la main.
- Poser les questions de [05-entretien.md](../questionnaires/05-entretien.md) telles quelles. Relancer seulement avec : « Pouvez-vous préciser ? » ou « Qu'avez-vous pensé à ce moment-là ? ».

## 10. Clôture (2 min)

> « Merci. Vous pouvez arrêter à tout moment, et vos données seront supprimées si vous le demandez. Vous pouvez aussi effacer les données de PrivateBrain depuis l'application, comme indiqué dans le guide. »

- Vérifier que la grille est complète.
- Vérifier que le participant n'a pas de mot de passe ni de valeur de note à noter dans la grille.
- Ne pas discuter des résultats avec le participant.

## 11. Neutralité : phrases interdites

| Phrase à éviter | Pourquoi |
|---|---|
| « Vous voyez, l'outil vous aide. » | oriente l'opinion |
| « Essayez cette fonction, elle est pratique. » | oriente le comportement |
| « Ce n'est pas grave si vous vous trompez. » | minimise l'erreur, alors qu'on la mesure |
| « Cette réponse est fausse. » (pendant la tâche) | révèle le verdict |
| « Vous faites bien. » | renforce le comportement |

À la place : « Que feriez-vous normalement ici ? » ou « Vous pouvez continuer quand vous êtes prêt. »
