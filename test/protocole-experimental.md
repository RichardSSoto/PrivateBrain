# Protocole expérimental — évaluation de PrivateBrain

[← Accueil](../README.md) · Documents liés : [plan d'analyse](plan-analyse.md) · [cle de reference](answer-key.md) · [script de l'expérimentateur](script-experimentateur.md) · [grille d'observation](grille-observation.md) · [évaluation de la confidentialité](evaluation-confidentialite.md) · [rapport pilote](rapport-pilote.md)

> **Statut : brouillon à valider.** Ce document ne doit pas être modifié après le début de la collecte principale, sauf par un amendement daté et justifié.
>
> **Dépôt public** : ce document ne contient aucune donnée de participant. Les données réelles sont conservées hors du dépôt.

---

## 1. Objectif

Évaluer dans quelle mesure PrivateBrain permet à des étudiants d'interroger leurs propres sources Web universitaires (Moodle UQAM, Mon Portail) dans une interface conversationnelle, tout en conservant le traitement sur leur ordinateur.

L'étude comporte deux volets distincts :

1. **Évaluation avec utilisateurs** (perception, réussite, temps, exactitude). Elle mesure ce que les participants font et pensent.
2. **Évaluation technique de la confidentialité** (TPE). Elle vérifie ce que le logiciel fait réellement. Elle ne mesure pas la perception des participants. Voir [evaluation-confidentialite.md](evaluation-confidentialite.md).

## 2. Questions de recherche

| RQ | Question | Mesures principales |
|---|---|---|
| RQ1 | Dans quelle mesure PrivateBrain est-il utilisable par des étudiants ? | SUS, F1 à F4, F16, observations, temps de prise en main |
| RQ2 | Dans quelle mesure PrivateBrain permet-il d'obtenir des informations exactes à partir de sources privées, avec un effort comparable ou réduit ? | T5, T6, T11, T12 : réussite, exactitude, temps, reformulations, aides |
| RQ3 | Dans quelle mesure l'organisation par espaces et discussions facilite-t-elle la gestion des informations ? | T1, T4, T7 : réussite, temps, aides |
| RQ4 | Comment les participants comprennent-ils et perçoivent-ils les mécanismes de confidentialité ? | C1 à C9, entretien |
| RQ5 | Comment les participants perçoivent-ils et utilisent-ils les fonctions avancées ? | T3, T8, T9, T10, T13 ; F5, F6, F12, F13, F14 |

RQ3, RQ4 et RQ5 font l'objet d'une analyse descriptive et qualitative. Elles ne sont pas testées par des hypothèses confirmatoires.

## 3. Hypothèses

| Hypothèse | Énoncé | Test (voir plan d'analyse) |
|---|---|---|
| H1 | Le temps médian d'accomplissement des tâches T5 est inférieur avec PrivateBrain (T5-B) qu'avec le navigateur seul (T5-A). | Wilcoxon apparié sur les différences, taille d'effet r, IC bootstrap |
| H2 | Non-infériorité : le taux de réussite avec PrivateBrain (T5-B) n'est pas inférieur à celui sans outil (T5-A) de plus de **10 points de pourcentage**. | Différence appariée de réussite, IC à 95 % ; conclusion seulement si la borne inférieure de l'IC est supérieure à −10 points |
| H3 | Le score SUS médian de PrivateBrain est supérieur à 68 (seuil de référence conventionnel, et non preuve universelle d'une bonne utilisabilité). | Wilcoxon à un échantillon sur (SUS − 68), présenté comme test de médiane |

**Précision sur H2.** Un résultat non significatif ne démontre pas l'équivalence. Avec 15 à 20 participants, H2 est exploratoire et sa puissance est limitée.

## 4. Conception

- **Type** : étude expérimentale intrasujet (chaque participant réalise les deux conditions), avec contrebalancement de l'ordre des conditions et des jeux de questions.
- **Conditions T5** :
  - T5-A : navigateur seul, sur le jeu X ou Y.
  - T5-B : PrivateBrain, sur l'autre jeu.
- **Contrebalancement** : deux groupes.
  - Groupe 1 : T5-A (jeu X) puis T5-B (jeu Y).
  - Groupe 2 : T5-B (jeu X) puis T5-A (jeu Y).
  - Le groupe est attribué en alternance selon l'ordre d'arrivée, et noté dans la grille d'observation.
- **Jeux X et Y** : équivalents par construction (même nombre de questions, même type d'information, difficulté comparable, références et sources comparables). L'équivalence est vérifiée pendant le pilote (voir [rapport-pilote.md](rapport-pilote.md)).
- **Modèle** : sont évalués les trois modèles locaux (Top 1, Top 2, Top 3). Le modèle par défaut est Top 1 pour les tâches de prise en main.
- **Aucune comparaison de modèles n'est présentée comme un classement objectif** : la qualité est évaluée par une grille (voir section 7).

## 5. Participants

### 5.1 Population

- **Étude principale** : étudiants de l'UQAM (profil A : compte Moodle UQAM et Mon Portail actifs).
- **Étude exploratoire ultérieure** : professeurs et employés. Ils ne sont pas inclus dans l'échantillon principal, car les tâches T11 et T12 sont conçues pour les étudiants.

### 5.2 Critères

- Inclusion : 18 ans ou plus ; compte actif Moodle UQAM et Mon Portail ; compréhension du français, de l'anglais ou de l'espagnol ; n'a jamais utilisé PrivateBrain ; ne fait pas partie de l'équipe de développement ; consentement signé.
- Exclusion : ordinateur ne répondant pas à la configuration minimale ; impossibilité d'installer Ollama et les modèles avant la séance.

### 5.3 Taille

- **Pilote** : 3 à 5 étudiants.
- **Étude principale** : 15 à 20 étudiants.
- Les participants du pilote ne sont pas inclus dans l'échantillon principal si le protocole est modifié après le pilote.

### 5.4 Caractéristiques collectées

Via le [questionnaire de profil](../questionnaires/01-profil.md) : programme et cycle, tranche d'âge, fréquence d'usage de Moodle et de Mon Portail, usage d'assistants conversationnels, aisance informatique, importance accordée à la confidentialité, et système d'exploitation. La compétence linguistique dans la langue de T9 est également notée.

### 5.5 Recrutement

Le mode de recrutement (courriel, annonce, sollicitation directe) et le lien avec l'équipe sont à décrire dans le rapport. Aucun lien de dépendance hiérarchique avec les participants (par exemple, étudiant de l'expérimentateur dans un cours) n'est acceptable sans mesure de protection définie par le comité d'éthique.

## 6. Matériel et environnement

- **Ordinateur du participant** : Windows 10 ou 11 (64 bits), 8 Go de mémoire minimum (16 Go recommandés), environ 12 Go libres, branché sur secteur pendant la séance.
- **Application** : PrivateBrain version figée (à indiquer dans le rapport), installée avant la séance.
- **Moteur local** : Ollama et les trois modèles (voir [docs/02-ollama-et-modeles.md](../docs/02-ollama-et-modeles.md)).
- **Sources** :
  - Comptes réels UQAM (Moodle, Mon Portail) pour T2, T5, T6, T11, T12 et les tâches de navigation. Les identifiants sont saisis par le participant seul.
  - Source de démonstration contrôlée, préparée par l'expérimentateur, **uniquement pour T13** (voir section 8).
- **Fiche matérielle** (facultative, avec accord) : [outils/README.md](../outils/README.md), qui relève la configuration et la vitesse du modèle.

## 7. Mesures

### 7.1 Mesures objectives (observées par l'expérimentateur)

| Mesure | Définition | Fichier |
|---|---|---|
| Verdict de tâche | réussie / partielle / échouée, donné par l'expérimentateur selon les critères de la tâche | [grille](grille-observation.md) |
| Réussite autonome | tâche réussie sans aide | grille |
| Réussite avec aide | tâche réussie après une aide de niveau 1, 2 ou 3 | grille |
| Échec malgré aide | tâche non réussie après aide | grille |
| Exactitude (T6, T11, T12) | correcte / partielle / incorrecte, selon la [cle de reference](answer-key.md) | answer-key |
| Temps | chronomètre de l'expérimentateur, de la première action après la consigne à la réussite (ou abandon, ou timeout) | grille |
| Temps par question (T11) | temps de chacune des dix questions et temps total | grille |
| Reformulations | nombre de reformulations par question (maximum 1 par question, voir section 9) | grille |
| Erreurs | nombre d'actions non pertinentes ou de chemins abandonnés | grille |
| Aides | niveau et nombre d'aides données | grille |

### 7.2 Mesures subjectives (questionnaires et entretien)

| Instrument | Contenu | Fichier |
|---|---|---|
| SUS (F-SUS) | 10 items, score de 0 à 100 | [02-sus.md](../questionnaires/02-sus.md) |
| Fonctionnalités | F1 à F16 | [03-fonctionnalites.md](../questionnaires/03-fonctionnalites.md) |
| Confidentialité et confiance | C1 à C9 | [04-confidentialite.md](../questionnaires/04-confidentialite.md) |
| Entretien final | 9 questions ouvertes ou notées | [05-entretien.md](../questionnaires/05-entretien.md) |
| Profil | caractéristiques (section 5.4) | [01-profil.md](../questionnaires/01-profil.md) |

### 7.3 Chronométrage

- Démarrage : première action du participant après la lecture de la consigne par l'expérimentateur.
- Fin : première action ou réponse satisfaisant les critères de la tâche.
- Abandon : arrêt volontaire de la tâche par le participant.
- Timeout : durée maximale par tâche, fixée avant le pilote dans le [script](script-experimentateur.md) et ajustée uniquement après le pilote.
- L'installation et la première synchronisation (T2) ne sont **pas** comprises dans le temps de T5. Ils sont mesurés séparément.

## 8. Tâches

Les tâches sont décrites dans [fiches-taches.md](fiches-taches.md). Résumé :

| Tâche | Objet | Source | Verdict |
|---|---|---|---|
| T1 | Créer un espace | application | réussite |
| T2 | Connecter Moodle et Mon Portail | comptes réels | réussite, durée mesurée à part |
| T3 | Utiliser une suggestion d'accueil | application | réussite, utilité (F5) |
| T4 | Créer une discussion | application | réussite |
| T5-A / T5-B | Trouver les réponses : navigateur seul puis PrivateBrain | comptes réels | réussite, exactitude, temps |
| T6 | Question composée | comptes réels | exactitude |
| T7 | Retrouver une discussion | application | réussite |
| T8 | Changer de modèle et comparer | comptes réels | prise en main ; qualité par grille |
| T9 | Interface et question dans une autre langue | comptes réels | réussite par langue |
| T10 | Libérer de l'espace sans perdre les discussions | application | réussite, compréhension |
| T11 | Dix questions composées (**inchangées**) | comptes réels | exactitude, réussite par question |
| T12 | Conversation sur un cours | comptes réels | exactitude |
| T13 | Nouveautés | **source de démonstration contrôlée** | détection des changements |

**Notes :**
- T11 conserve exactement ses dix questions. Seules les règles autour (comptage des reformulations, verdict donné par l'expérimentateur, aides) sont précisées.
- T13 est évaluée dans un environnement contrôlé et non sur les comptes UQAM réels. La fiche de tâche le précise au participant.

## 9. Règles communes

- **Verdict** : donné par l'expérimentateur, jamais par le participant. Le participant peut dire qu'il a terminé ou qu'il ne sait pas.
- **Reformulation** : maximum **une** reformulation par question, dans toutes les tâches (T5-B, T6, T11, T12). Cette règle reprend celle de T11 ; elle est à valider au pilote.
- **Aide** : trois niveaux (voir [script](script-experimentateur.md)). Une aide est déclenchée après 60 secondes de blocage, puis à chaque nouveau blocage. Une réussite avec aide n'est pas comptée comme une réussite autonome.
- **Consignes** : identiques pour tous les participants, lues dans le [script](script-experimentateur.md).
- **Neutralité** : l'expérimentateur ne donne pas d'avis sur l'outil, ne tape jamais à la place du participant, et regarde ailleurs pendant la saisie des identifiants.

## 10. Déroulement d'une session

| Étape | Durée indicative | Contenu |
|---|---|---|
| 0. Avant la séance | 30 à 45 min, à domicile | Consentement, installation, Ollama et modèles, premier démarrage (étapes 1 à 3) |
| 1. Accueil | 3 min | Script d'introduction, rappel du consentement et du droit de retrait |
| 2. Profil | 3 min | [01-profil.md](../questionnaires/01-profil.md) |
| 3. Mise en place | 10 à 15 min | T1 à T4 (la synchronisation de T2 se poursuit) |
| 4. T5 | 15 min | T5-A et T5-B, ordre selon le groupe |
| 5. Tâches suivantes | 25 min | T6 à T13 |
| 6. Questionnaires | 8 min | [SUS](../questionnaires/02-sus.md), [fonctionnalités](../questionnaires/03-fonctionnalites.md), [confidentialité](../questionnaires/04-confidentialite.md) |
| 7. Entretien | 7 min | [05-entretien.md](../questionnaires/05-entretien.md), audio si accepté |
| 8. Clôture | 2 min | Rappel des droits, effacement éventuel des données, remerciements |

Durée totale visée : 70 à 85 minutes (cohérente avec le [consentement](../consentement.md)). Le pilote valide ou corrige cette durée.

## 11. Données et confidentialité

Deux régimes de données coexistent.

1. **Données de PrivateBrain** : pages, documents, discussions, identifiants et journaux restent sur l'ordinateur du participant. Ce régime est décrit dans [docs/06-apres-le-test.md](../docs/06-apres-le-test.md).
2. **Données de recherche** : copiées par l'équipe. Elles comprennent :
   - le code participant (pseudonyme), les chronomètres, les verdicts, les niveaux d'aide et les reformulations ;
   - les réponses aux questionnaires et l'entretien ;
   - les **extraits pseudonymisés** utilisés pour la double évaluation (question, réponse du participant limitée aux éléments nécessaires, référence, verdict, critères).

Règles des données de recherche :
- **Pseudonymisation** : le code participant (P01, P02…) est conservé. Les données ne sont donc pas anonymisées au sens strict. Le rapport utilise le terme « pseudonymisées ».
- **Aucun** identifiant, mot de passe, valeur de note ou contenu personnel complet n'est copié.
- **Stockage** : chiffré, hors du dépôt public, accès limité aux personnes listées dans le consentement.
- **Extraits** : conservés jusqu'à la fin de la double évaluation, du calcul du kappa pondéré et de la résolution documentée des désaccords, puis supprimés. Les règles de conservation exigées par le comité d'éthique et l'établissement prévalent.
- **Ce qui reste après l'étude** : verdicts codés, statistiques et résultats agrégés nécessaires à l'analyse, selon les règles institutionnelles.

La durée exacte de conservation n'est pas fixée tant que le comité d'éthique ne l'a pas confirmée.

## 12. Cle de reference et double evaluation

Voir [answer-key.md](answer-key.md) pour la grille et la procédure.

- Un premier évaluateur (l'expérimentateur) établit le verdict pendant la session.
- Un second évaluateur indépendant réévalue un sous-échantillon d'environ 30 % des réponses, à partir des extraits, sans voir le verdict du premier.
- Le kappa pondéré et l'accord brut sont calculés avant toute résolution de désaccord.

## 13. Phases de l'étude

| Phase | Contenu | Sortie |
|---|---|---|
| 0. Préparation | Protocole, plan d'analyse, cle de reference, script, grille, consentement, approbation éthique | documents validés, datés |
| 1. Pilote | 3 à 5 étudiants ; validation des critères (voir [rapport-pilote.md](rapport-pilote.md)) | rapport pilote, amendements documentés |
| 2. Étude principale | 15 à 20 étudiants, protocole gelé | données de recherche |
| 3. Analyse et rédaction | plan d'analyse, TPE, discussion, menaces à la validité | chapitre d'évaluation |

## 14. Menaces à la validité (à développer dans le rapport)

- **Interne** : effets d'apprentissage et d'ordre (contrebalancés), différences de difficulté entre les jeux X et Y, rôle de l'expérimentateur, réponses déjà connues du participant.
- **Externe** : échantillon d'étudiants d'un seul établissement, configuration matérielle propre à chaque participant, modèles locaux spécifiques.
- **De construction** : un SUS n'est pas une mesure complète de la qualité de l'expérience ; le verdict d'exactitude dépend de la cle de reference.
- **Statistique** : petit échantillon, puissance limitée, multiplicité des comparaisons.
- **Confidentialité** : la perception des participants ne prouve pas l'architecture ; la TPE ne couvre que la version et les scénarios testés.

## 15. Éthique

- Approbation du comité d'éthique **avant tout recrutement**, y compris pour le pilote si celui-ci entre dans le cadre de la recherche. Numéro : [à compléter].
- Consentement écrit ou électronique : [consentement.md](../consentement.md).
- Droit de retrait à tout moment, avec destruction des données de recherche du participant.
