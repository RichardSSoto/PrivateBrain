# Cle de reference et procedure de verdict

[← Protocole expérimental](protocole-experimental.md) · [Accueil](../README.md)

> **Modèle vierge.** Ce fichier ne contient aucune réponse réelle. Les réponses des participants et les références relevées dans leurs comptes ne sont jamais déposées dans le dépôt public. Elles sont conservées dans un espace chiffré, hors dépôt, selon la section 11 du [protocole](protocole-experimental.md).

## 1. Principe

Les comptes UQAM sont réels : la réponse attendue varie d'un participant à l'autre. La référence n'est donc pas écrite à l'avance pour chaque étudiant. En revanche, **la grille est fixée à l'avance** : c'est elle qui définit ce qui compte comme correct, partiel ou incorrect. L'expérimentateur applique la grille ; il ne décide pas au cas par cas.

## 2. Procédure pendant la séance

Pour chaque question de T6, T11 et T12 :

1. Lire la réponse de PrivateBrain.
2. Consulter la source UQAM concernée (Moodle ou Mon Portail) sur l'écran du participant, sans noter les valeurs.
3. Relever la **référence** selon les éléments de la grille (section 3), en notant seulement ce qui est demandé.
4. Noter la **source consultée** (Moodle, Mon Portail, page ou onglet) et l'**horodatage** de la vérification.
5. Attribuer le **verdict** : correcte, partielle ou incorrecte, avec le critère qui le justifie.
6. Consigner l'**extrait pseudonymisé** (section 4) dans l'espace de stockage prévu.

Le participant peut demander à masquer une valeur à l'écran. L'expérimentateur n'enregistre alors que le verdict et le critère.

## 3. Grille de référence par question

Pour chaque question, la grille comprend :

- **Éléments indispensables** : ce que la réponse doit contenir pour être correcte.
- **Réponses alternatives acceptables** : formulations ou valeurs équivalentes (par exemple « 15/25 » et « 60 % », si la même information).
- **Erreurs critiques** : une erreur sur ce point rend la réponse incorrecte, même si le reste est juste.
- **Critères de classement** :
  - **correcte** : tous les éléments indispensables sont présents, sans erreur critique ; les éléments non demandés éventuels sont exacts ;
  - **partielle** : au moins un élément indispensable manque ou est imprécis, ou un élément non demandé est faux, sans erreur critique sur la réponse principale ;
  - **incorrecte** : erreur critique, information inventée, ou « pas de réponse » alors que l'information existe dans la source.

### 3.1 T6 (question composée, 2 questions)

| Question | Éléments indispensables | Erreur critique |
|---|---|---|
| T6-1 : professeur et notes du cours indiqué | enseignant (Moodle) **et** note (Mon Portail) | nom d'enseignant ou note erronés, ou note d'un autre cours |
| T6-2 : note nécessaire à l'examen final | pondération de l'examen et note minimale calculée, avec le raisonnement | calcul inexact ou inexistant |

### 3.2 T11 (dix questions, inchangées)

Les questions sont celles de [fiches-taches.md](fiches-taches.md). Pour chaque question, la grille reprend la forme de réponse attendue de l'[aide-mémoire](aide-memoire.md).

| # | Éléments indispensables | Erreur critique |
|---|---|---|
| 1 | enseignant (Moodle) **et** note finale (Mon Portail) | enseignant ou note erronés |
| 2 | note actuelle (%) **et** critères de réussite du plan | note actuelle erronée ; critère inventé |
| 3 | pondération de l'examen final **et** note minimale requise, avec calcul | pondération ou calcul inexacts |
| 4 | verdict (réussi / échoué), pourcentage final projeté **et** note lettre | verdict inversé ; note lettre inventée quand le plan n'en donne pas |
| 5 | résultats de l'intra **et** de l'examen final, **et** leur pondération | un des deux résultats manquant ou erroné |
| 6 | deux groupes de notes (individuel, équipe) **et** valeur de chaque catégorie | catégorie oubliée ou pondération erronée |
| 7 | liste des cours Moodle, avec sigle, titre, note lettre et enseignant | cours inventé ; cours manquant ou en trop |
| 8 | nombre de cours A- ou mieux **et** liste | nombre inexact ; cours en trop ou manquant |
| 9 | nombre de cours B ou moins **et** liste avec enseignant | nombre inexact ; cours en trop ou manquant |
| 10 | nombre de cours avec la lettre indiquée **et** liste | nombre inexact ; cours en trop ou manquant |

Règle de liste (questions 7 à 10) : une liste est **correcte** si elle ne manque aucun élément et n'en contient aucun en trop. Un seul élément manquant ou en trop donne **partielle**. Plusieurs éléments erronés donnent **incorrecte**.

### 3.3 T12 (conversation sur un cours, 4 messages)

| Message | Éléments indispensables |
|---|---|
| 1 | plan de cours (Moodle) et résultats (Mon Portail) du cours indiqué |
| 2 | critères de réussite du plan de cours |
| 3 | vérification du respect des critères, avec les résultats réels |
| 4 | notes des éléments individuels et des travaux d'équipe, avec leur valeur |

Un message ne reprend pas le sigle : le contexte doit être conservé par la discussion. Une réponse qui perd le cours est **incorrecte** pour ce message.

## 4. Extrait pseudonymisé (contenu autorisé)

Un extrait par question évaluée. Il contient uniquement :

1. code participant (P01, P02…), tâche et numéro de question ;
2. question posée ;
3. réponse du participant, **limitée aux éléments évalués** (par exemple « enseignant : [oui/non] », « note : [présente/absente] ») lorsque la réponse complète n'est pas nécessaire ;
4. référence relevée selon la grille, et source consultée avec l'horodatage ;
5. verdict du premier évaluateur ;
6. critère appliqué.

**Interdit dans un extrait** : identifiant, mot de passe, adresse courriel, valeur de note qui n'est pas strictement nécessaire à l'évaluation, nom de cours ou d'enseignant si le critère ne l'exige pas, contenu personnel complet.

## 5. Double évaluation

- Le second évaluateur travaille à partir des **extraits**, sans voir le verdict du premier.
- Il applique la même grille et attribue son propre verdict.
- Les verdicts sont comparés après la fin des deux classements, avant toute résolution de désaccord (voir [plan d'analyse](plan-analyse.md), section 7).

## 6. Fiche de vérification de l'expérimentateur (modèle)

| Code | Tâche / question | Source consultée | Horodatage | Verdict | Critère appliqué |
|---|---|---|---|---|---|
| P__ | T11-__ | Moodle / Mon Portail | __:__ | correcte / partielle / incorrecte | __ |

## 7. Qualité des réponses (T8 et T9)

### 7.1 T8 : comparaison des modèles

Pour les mêmes questions posées sur Top 1, Top 2 et Top 3 :

- l'expérimentateur évalue chaque réponse avec la grille d'exactitude de la section 3 (correcte, partielle, incorrecte) ;
- la note de qualité du participant (1 à 5) est recueillie séparément, comme mesure subjective ;
- l'ordre des modèles est attribué selon le groupe de contrebalancement.

### 7.2 T9 : langues

Les questions sont fournies par l'expérimentateur, en français, en anglais et en espagnol, et sont **sémantiquement équivalentes**. Un tableau de référence par langue est préparé avant le pilote.

| Langue | Question | Éléments indispensables |
|---|---|---|
| Français | à compléter (à valider au pilote) | à compléter |
| Anglais | à compléter (à valider au pilote) | à compléter |
| Espagnol | à compléter (à valider au pilote) | à compléter |

Une personne compétente dans chaque langue vérifie les références. Le participant est invité à indiquer sa compétence dans la langue.

## 8. T13 : source de démonstration

La source de démonstration contient des informations dont l'état est connu à chaque instant.

| Élément | État initial | Changement introduit | État après changement | Attendu pour « nouveauté » |
|---|---|---|---|---|
| à compléter | ancien | aucun | ancien | non |
| à compléter | ancien | ajout | nouveau | oui |
| à compléter | ancien | modification | modifié | oui |

Le taux de détection et la distinction entre nouveautés et informations anciennes sont calculés à partir de ce tableau, et non à partir de l'impression du participant.

## 9. Versions et amendements

| Version | Date | Modification | Auteur |
|---|---|---|---|
| 0.1 | à compléter | modèle initial | à compléter |

## 10. Liste des personnes autorisées

Voir le [consentement](../consentement.md) (liste nominative à compléter).

## 11. Conservation

Les extraits détaillés sont supprimés après la double évaluation, le calcul du kappa pondéré et la résolution documentée des désaccords, sous réserve des exigences du comité d'éthique et de l'établissement. Les verdicts codés et les résultats agrégés suivent les règles institutionnelles.
