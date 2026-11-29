# Plan d'analyse (figé avant la collecte principale)

[← Protocole expérimental](protocole-experimental.md) · [Accueil](../README.md)

> Ce plan est fixé avant la collecte principale. Toute modification après le début de la collecte doit être datée et justifiée dans le rapport.

## 1. Principes

- Les hypothèses confirmatoires sont H1, H2 et H3 seulement. RQ3, RQ4 et RQ5 sont descriptives et qualitatives.
- Les tailles d'effet et les intervalles de confiance sont présentés en priorité. Les p-values sont rapportées avec prudence.
- Avec 15 à 20 participants, les résultats sont présentés comme exploratoires.
- Les données analysées sont celles de la [grille d'observation](grille-observation.md), des [questionnaires](../questionnaires/) et de la double évaluation de la [cle de reference](answer-key.md).
- Les données exclues (par exemple session interrompue techniquement) sont listées avec la raison, et non supprimées silencieusement.

## 2. Descriptif

Pour chaque mesure continue : médiane, IQR, minimum, maximum, moyenne et écart-type.

Pour chaque mesure binaire ou catégorielle : effectifs et pourcentages.

Présentés par condition (T5-A, T5-B), par tâche, et par groupe de contrebalancement. Le groupe est présenté comme variable de contrôle, pas comme facteur confirmatoire.

## 3. Analyse de H1 (temps T5)

- Unité : différence appariée par participant, d = temps T5-A − temps T5-B (positive si PrivateBrain est plus rapide).
- Analyse de l'effet : test de Wilcoxon apparié sur les différences. Il porte sur les rangs des différences ; il ne compare pas directement deux médianes.
- Taille d'effet : r = Z / √N.
- Intervalle de confiance : bootstrap (10 000 rééchantillonnages) de la médiane des différences, et de la différence moyenne.
- Les temps des abandons et des timeouts ne sont pas exclus. Ils sont traités avec la valeur du timeout et signalés ; une analyse de sensibilité sans eux est rapportée.

## 4. Analyse de H2 (réussite T5, non-infériorité)

- Unité : réussite binaire par tâche et par condition (une réussite = verdict « réussie », avec ou sans aide, à présenter séparément).
- Différence : p(T5-B) − p(T5-A), calculée sur les paires.
- Test : McNemar sur les paires discordantes, et IC à 95 % de la différence (méthode exacte ou de Newcombe-Wilson pour paires).
- Marge : −10 points de pourcentage (fixée avant le pilote).
- Conclusion : non-infériorité seulement si la borne inférieure de l'IC à 95 % est supérieure à −10 points. Sinon, le résultat est non concluant.
- Présentation : H2 est exploratoire avec 15 à 20 participants.

## 5. Analyse de H3 (SUS)

- Calcul du score SUS par participant : items impairs, score − 1 ; items pairs, 5 − score ; somme des dix contributions × 2,5 ; intervalle 0 à 100.
- Statistiques : moyenne, médiane, écart-type, IQR.
- Test : Wilcoxon à un échantillon sur (SUS − 68). Ce test porte sur la médiane de la distribution ; il est présenté comme tel, et non comme un test de moyenne.
- Taille d'effet : r.
- Un participant dont plus de deux items sont manquants est exclu du calcul SUS et signalé.

## 6. Analyse des autres mesures

| Mesure | Analyse |
|---|---|
| Temps par question (T11) | médiane, IQR, présentation par question ; pas de test confirmatoire |
| Reformulations | effectifs par tâche et par condition ; médiane |
| Aides | effectifs par niveau et par tâche |
| F1 à F16, C1 à C9 | distributions (effectifs par niveau de Likert), médiane, pourcentage d'accord (4 ou 5) ; N/A exclus et signalés |
| Exactitude T6, T11, T12 | distribution correcte / partielle / incorrecte, par question |
| T8 (qualité) | notes de la grille (voir [answer-key.md](answer-key.md)) ; médianes par modèle ; comparaison descriptive |
| T9 | réussite par langue, effectifs |
| T13 | taux de détection des changements connus, distinction nouveautés / informations anciennes |

## 7. Concordance entre évaluateurs

- Échantillon : environ 30 % des extraits de T6, T11 et T12, sélectionnés aléatoirement (graine fixée et consignée).
- Deux évaluateurs indépendants, même grille, sans voir le verdict de l'autre.
- Mesures : kappa pondéré (poids quadratiques, car les catégories sont ordonnées : correcte, partielle, incorrecte) et pourcentage d'accord brut.
- Calcul avant toute résolution de désaccord. La résolution est documentée (qui, quand, quelle règle).
- Interprétation : indiquer la valeur et l'intervalle de confiance du kappa.

## 8. Analyse qualitative

- Source : réponses à l'entretien final et commentaires libres des questionnaires.
- Méthode : analyse thématique. Un codebook est rédigé avant la lecture des entretiens à partir des RQ et des thèmes du protocole (facilité, rapidité, pertinence, manque de clarté, confiance, confidentialité, fonctionnalités manquantes).
- Deux codages indépendants sur un sous-ensemble, puis accord sur les codes.
- Présentation : fréquence de chaque thème (nombre de participants) et citations anonymisées, identifiées par code (P01, P02…).

## 9. Données manquantes et exclusions

- Un participant est exclu des analyses qui le concernent seulement pour une raison documentée (par exemple, non-consentement retiré, incident technique rendant la tâche impossible).
- Les valeurs manquantes ne sont pas imputées pour les tests confirmatoires.
- Chaque exclusion est présentée dans le rapport avec sa raison.

## 10. Logiciel et reproductibilité

- Les calculs sont réalisés avec un script versionné, conservé hors du dépôt public (il ne contient aucune donnée).
- La graine du tirage des extraits et celle du bootstrap sont consignées.
- Les sorties (tableaux, figures) sont générées par ce script.

## 11. Correspondance RQ / hypothèse / analyse

| RQ | Hypothèse | Analyse |
|---|---|---|
| RQ1 | H3 | SUS, F1 à F4, F16 |
| RQ2 | H1, H2 | T5, T6, T11, T12 : temps, réussite, exactitude |
| RQ3 | — | T1, T4, T7 : descriptif |
| RQ4 | — | C1 à C9, entretien : descriptif et thématique |
| RQ5 | — | T3, T8, T9, T10, T13 ; F5, F6, F12, F13, F14 : descriptif |
