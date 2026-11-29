# Évaluation technique de la confidentialité (TPE)

[← Protocole expérimental](protocole-experimental.md) · [Accueil](../README.md)

> Ce volet vérifie **ce que le logiciel fait**. Il ne mesure pas la perception des participants (voir RQ4 dans le [protocole](protocole-experimental.md)). Les deux conclusions sont présentées séparément.
>
> **Statut** : protocole et pré-audit statique. Les tests dynamiques ci-dessous ne sont pas encore réalisés. Aucune conclusion de conformité ne doit être publiée avant leur exécution.

---

## 1. Affirmations à vérifier

Chaque affirmation publique doit correspondre à une preuve. Le tableau de la section 8 suit ces affirmations.

| ID | Affirmation | Où elle est écrite |
|---|---|---|
| A1 | Le modèle de langage fonctionne localement ; aucun service d'IA en ligne n'est utilisé pendant l'étude. | [consentement.md](../consentement.md), [docs/00](../docs/00-avant-de-commencer.md) |
| A2 | Les données consultées ne sont pas envoyées aux serveurs de l'équipe de développement. | [README.md](../README.md) |
| A3 | L'application ne collecte aucune statistique d'utilisation et n'envoie rien à l'équipe. | [docs/00](../docs/00-avant-de-commencer.md) |
| A4 | Les seules connexions réseau sont celles vers les sites connectés par l'utilisateur (Moodle, Mon Portail, Microsoft pour la connexion). **Reformulation à évaluer** : le pré-audit montre des téléchargements de modèles depuis des hôtes tiers (section 2). | [docs/00](../docs/00-avant-de-commencer.md) |
| A5 | Les identifiants sont conservés chiffrés dans le coffre du système (Windows). | [docs/00](../docs/00-avant-de-commencer.md) |
| A6 | Les conversations, pages et documents sont stockés dans un dossier local de l'application. | [docs/06](../docs/06-apres-le-test.md) |
| A7 | « Effacer les connaissances de ce compte » supprime les pages, fragments et PDF d'un site, sans supprimer les discussions. | [docs/06](../docs/06-apres-le-test.md) |
| A8 | « Effacer toutes mes données » supprime espaces, sites, discussions, documents, mots de passe, sessions, copies de sécurité et journaux. | [docs/06](../docs/06-apres-le-test.md) |
| A9 | Pendant l'étude, aucun fournisseur en ligne (Gemini, OpenAI, Anthropic) n'est utilisé. | [docs/00](../docs/00-avant-de-commencer.md), [docs/03](../docs/03-premier-demarrage.md) |

## 2. Pré-audit statique (code source, hors tests)

Recherche sur le code de l'application (TypeScript, Python, Rust) : mots-clés de télémétrie, d'analyse et de fournisseurs, et adresses Web codées en dur.

| Constat | Détail | Conséquence |
|---|---|---|
| Aucun mot-clé de télémétrie ou d'analyse dans le code de l'application | recherche « telemetry », « analytics », « sentry », « posthog », « mixpanel », « segment », hors bibliothèques tierces | A3 reste à vérifier dynamiquement, y compris pour les bibliothèques tierces embarquées (voir ci-dessous) |
| Fournisseurs en ligne présents dans le code | Gemini, OpenAI et Anthropic apparaissent dans le panneau de réglages des modèles, dans les valeurs par défaut et dans la passerelle `llm.py` de la passerelle locale | A1 et A9 dépendent de la **configuration** : il faut vérifier qu'aucune clé n'est enregistrée et qu'aucun appel n'est émis |
| Adresses Web codées en dur | `moodle.uqam.ca` et `monportail.uqam.ca` (sites connectés), `outlook.office.com` (dans la fenêtre de création d'espace), `ollama.com` (lien dans l'assistant de démarrage) | `outlook.office.com` et `ollama.com` doivent être identifiés : lien ouvert dans le navigateur, ou requête réseau ? |
| Adresse locale | `127.0.0.1` (service local) | cohérent avec A1 |
| Téléchargements de modèles d'aide à la recherche et d'OCR | modèles d'embedding téléchargés depuis `huggingface.co`, avec miroir `hf-mirror.com` ; modèles OCR depuis `modelscope.cn` (fichiers `resolve`) | **contredit A4 telle qu'écrite** : une destination tierce est contactée, au moins au premier démarrage ou à la première synchronisation. Il faut mesurer quand, et si une donnée utilisateur est transmise (attendu : requête de fichier seulement) |
| Bibliothèque `huggingface_hub` dans le runtime embarqué | le module de télémétrie est présent dans l'environnement Python livré | à vérifier : si la bibliothèque est appelée pendant l'utilisation, une requête peut partir ; vérifier la configuration qui désactive la télémétrie |
| Requêtes HTTP vers les sites connectés | `moodle_ws.py`, `page_harvest.py`, `politeness.py` (consultation des pages et de `robots.txt`) | attendu ; à confirmer que les seules hôtes contactées sont ceux de l'utilisateur |
| Blocage des scripts d'analyse de sites | `page_harvest.py` filtre les domaines de mesure d'audience (Google Analytics, etc.) lors de la consultation des pages | indique que l'application ne transmet pas ces requêtes ; ne prouve pas l'absence de trafic |

Ce pré-audit ne prouve pas l'absence de trafic : il indique seulement où porter les tests dynamiques.

## 3. Environnement de test

- Ordinateur dédié, Windows 10 ou 11 (64 bits), version de PrivateBrain notée.
- Ordinateur **hors** de la session d'un participant réel.
- Comptes de test : un compte Moodle et un compte Mon Portail de démonstration, ou les comptes de l'équipe, sans données personnelles. Les comptes réels de participants ne sont pas utilisés pour cette évaluation.
- Trois modèles locaux installés (Top 1, Top 2, Top 3).
- Journal de l'essai : date, version, opérations effectuées, sorties brutes conservées hors dépôt.

## 4. Tests de flux réseau

### 4.1 Méthode

Deux niveaux complémentaires, car le contenu HTTPS est chiffré :

1. **Destinations et processus** : connexions sortantes par processus (nom de l'exécutable), adresse distante et port, pendant chaque scénario. Outils possibles : `Get-NetTCPConnection` (PowerShell) couplé à `Get-Process`, ou un moniteur réseau par processus.
2. **Résolution DNS** : noms de domaine demandés pendant chaque scénario.

Chaque scénario est exécuté en partant d'un état sans connexion établie, et les sorties sont horodatées.

### 4.2 Scénarios

| Scénario | Action | Attendu (à vérifier) |
|---|---|---|
| S1 | Démarrage de l'application, premier écran | aucune connexion vers un service distant hors mise à jour explicite |
| S2 | Connexion Moodle (fenêtre de connexion) | destinations Moodle et Microsoft uniquement |
| S3 | Connexion Mon Portail | destinations Mon Portail et Microsoft uniquement |
| S4 | Synchronisation d'un espace | destinations des sites connectés ; aucune autre |
| S5 | Question au chatbot (Top 1), question déterministe et question avec modèle | aucune destination distante ; Ollama en local uniquement |
| S6 | Changement de modèle (Top 2, Top 3) | idem S5 |
| S7 | Ouverture de la page « Réglages → Fournisseurs et modèles » | aucune requête vers un fournisseur ; aucune clé enregistrée |
| S8 | Suppression (section 5) | aucune communication distante |
| S9 | Création d'espace et clic sur les liens d'aide | distinguer lien ouvert dans le navigateur (hors application) et requête de l'application |

Pour chaque destination non attendue : identifier le processus, la fonction déclenchante si possible, et si la communication contient des données de l'utilisateur.

### 4.3 Résultat

Tableau : scénario, processus, destination, port, données transmises (oui / non / inconnu), justification.

## 5. Stockage et suppression

### 5.1 Inventaire

Avant et après les scénarios S2 à S6, lister l'arborescence du dossier de données de l'application (voir [docs/06](../docs/06-apres-le-test.md)) : fichiers, tailles, dates de modification. Ne pas ouvrir ni copier de contenu personnel en dehors du poste de test.

| Élément | Emplacement attendu | Vérification |
|---|---|---|
| Base de données (discussions, espaces, métadonnées) | dossier de données | inventaire et taille |
| Pages et documents téléchargés, index de recherche | dossier de données | inventaire |
| Sessions de connexion | dossier `browser-profiles` | inventaire |
| Journaux (`desktop.log`, `traza.log`) | dossier de données | inventaire ; contenu du journal de trace : présence de textes de questions |
| Identifiants | coffre Windows (à confirmer) | voir 5.2 |

### 5.2 Identifiants (A5)

Ne pas considérer le chiffrement comme acquis. À vérifier :
- que les identifiants n'apparaissent pas en clair dans la base, les journaux ou les fichiers de configuration ;
- que le coffre Windows contient bien une entrée pour l'application, sans afficher le secret.

### 5.3 Suppression (A7, A8)

Pour chacune des deux opérations :

1. Capturer l'inventaire (5.1) et le nombre de lignes de la base avant opération.
2. Exécuter l'opération.
3. Capturer l'inventaire après opération.
4. Vérifier :
   - disparition des enregistrements de la base (et non seulement du contenu visible) ;
   - disparition des fichiers associés ;
   - fichiers temporaires, caches et journaux ;
   - copies de sécurité éventuelles (« copies de sécurité » mentionnées dans la documentation) ;
   - possibilité de retrouver les données après suppression (récupération sur le système de fichiers, sans outil intrusif, avec consignation).

Distinguer dans le rapport : « Effacer les connaissances de ce compte » (les discussions doivent subsister) et « Effacer toutes mes données » (tout doit disparaître).

## 6. Modèles locaux (A1, A9)

Pour chacun des trois modèles (Top 1, Top 2, Top 3) :

- vérifier, dans S5, que la génération est effectuée par le service local ;
- vérifier qu'aucune requête vers un fournisseur n'est émise ;
- noter le temps de chargement et l'utilisation mémoire (utile pour expliquer les temps de réponse dans le rapport).

Vérifier aussi qu'un modèle en ligne configuré (si l'option existe) n'est pas sélectionné par défaut, et que le sélecteur ne propose pas de fournisseur en ligne pendant l'étude.

## 7. Journaux et diagnostic

- Le paquet de diagnostic (« Créer un paquet de diagnostic ») doit être vérifié : il ne doit contenir ni clé, ni mot de passe, ni contenu de cours si l'option « trace des questions » n'est pas cochée.
- Le journal de trace peut contenir le texte des questions : vérifier sa présence et son emplacement, et l'indiquer dans le guide de suppression.

## 8. Matrice de conformité

À compléter après les tests. Une ligne par affirmation.

| ID | Affirmation | Preuve | Résultat | Limites |
|---|---|---|---|---|
| A1 | Modèle local, aucun service en ligne | S5, S6, section 6 | à vérifier | version et configuration testées |
| A2 | Données non envoyées à l'équipe | S1 à S9 : aucune destination de l'équipe | à vérifier | |
| A3 | Aucune statistique d'utilisation | S1 à S9 ; pré-audit (section 2) | à vérifier | |
| A4 | Seules les connexions vers les sites connectés | S2 à S4 ; S9 | à vérifier | liste réelle des destinations à établir |
| A5 | Identifiants chiffrés dans le coffre | section 5.2 | à vérifier | |
| A6 | Stockage local dans un dossier | section 5.1 | à vérifier | |
| A7 | Effacer les connaissances de ce compte | section 5.3 | à vérifier | |
| A8 | Effacer toutes mes données | section 5.3 | à vérifier | copies de sécurité et journaux |
| A9 | Aucun fournisseur en ligne pendant l'étude | S7 ; configuration ; pré-audit | à vérifier | dépend de la configuration du poste |

**Règles de rédaction du résultat :**
- une affirmation est dite « confirmée » seulement si la preuve couvre la version et le scénario ;
- sinon, elle est dite « confirmée pour la version X et les scénarios Y » ;
- une affirmation contredite par un test est corrigée dans la documentation publique avant la collecte.

## 9. Liste des destinations attendues

La liste réelle doit être établie par les tests. Une première liste de travail, à confirmer ou corriger :

| Destination | Raison | Statut |
|---|---|---|
| moodle.uqam.ca | connexion et synchronisation Moodle | attendue |
| monportail.uqam.ca | connexion et synchronisation Mon Portail | attendue |
| Microsoft (connexion UQAM) | authentification | attendue |
| 127.0.0.1 (service local) | modèle et recherche | attendue |
| Fournisseurs en ligne (Gemini, OpenAI, Anthropic) | non prévus pendant l'étude | à confirmer absente |
| outlook.office.com | lien dans la création d'espace | à confirmer (lien navigateur ou requête) |
| ollama.com | lien d'installation | à confirmer (lien navigateur ou requête) |
| huggingface.co et hf-mirror.com | téléchargement des modèles d'embedding (premier démarrage ou première synchronisation) | à documenter : moment, fichiers, aucune donnée utilisateur transmise |
| modelscope.cn | téléchargement des modèles OCR | à documenter : moment, fichiers, aucune donnée utilisateur transmise |
| Hôtes de télémétrie de `huggingface_hub` | présents dans le runtime embarqué | à confirmer absents pendant les scénarios S1 à S9 |

## 10. Livrables

- Inventaire réseau par scénario (sorties brutes conservées hors dépôt).
- Inventaire de stockage avant et après suppression.
- Matrice de conformité (section 8) datée et signée par la personne qui a réalisé les tests.
- Liste des écarts et des corrections de la documentation.
