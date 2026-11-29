# 1. Installer l'application

[← Avant de commencer](00-avant-de-commencer.md) · Suivant : [Ollama et modèles →](02-ollama-et-modeles.md)

## Vidéo (Windows)

Regardez le pas-à-pas avant ou pendant l'installation :

**[▶ Vidéo d'installation](https://github.com/RichardSSoto/PrivateBrain/releases/download/v0.1.1/installation.mp4)** · [Captures étape par étape](video/README.md)

> La vidéo et les captures ont été enregistrées avec une version précédente : le nom de l'application
> (« PrivateBrain ») et celui du fichier d'installation peuvent différer légèrement, les étapes
> restent les mêmes.

Téléchargez le fichier dans **[Releases](https://github.com/RichardSSoto/PrivateBrain/releases/latest)** (section
*Assets*).

| Système | Fichier |
|---|---|
| Windows 10 / 11 (64 bits) | `PrivateBrain_<version>_x64-setup.exe` (≈ 570 Mo) |

Cette version de l'étude est **uniquement pour Windows**.

> **Version de test non signée.** Cette version pilote n'est pas encore signée par un certificat
> commercial. Windows affichera donc un avertissement la première fois. Les étapes
> ci-dessous expliquent comment continuer. Ne téléchargez l'application **que depuis ce dépôt**.

## Windows

1. Double-cliquez sur `PrivateBrain_<version>_x64-setup.exe`. Le fichier est volumineux
   (≈ 570 Mo) : l'installation prend quelques dizaines de secondes de plus que d'habitude.
2. Si Windows affiche **« Windows a protégé votre ordinateur »** (SmartScreen) : cliquez sur
   **Informations complémentaires**, puis **Exécuter quand même**. L'éditeur apparaît comme
   « Éditeur inconnu » : c'est normal pour cette version.
3. Choisissez la langue de l'installateur, puis suivez les étapes. L'installation se fait pour
   votre compte seulement : **aucun droit administrateur** n'est nécessaire.
4. Ouvrez **PrivateBrain** depuis le menu Démarrer.

**Premier démarrage.** La première ouverture peut prendre **quelques dizaines de secondes** : une
fenêtre « Démarrage de l'environnement local… » s'affiche pendant que l'application se prépare. Votre
antivirus peut ralentir cette étape ; attendez sans relancer l'application. Si un message d'erreur
avec un bouton **Réessayer** apparaît, cliquez dessus une fois.

**L'application reste active en arrière-plan.** Quand vous fermez la fenêtre avec la croix,
PrivateBrain continue de tourner (icône près de l'horloge) pour se rouvrir instantanément. Pour la
quitter complètement : clic droit sur l'icône → **Quitter complètement**. Vous pouvez aussi
désactiver ce comportement dans l'accueil de l'application (carte **Arrière-plan**). Voir
[Après le test](06-apres-le-test.md#garder-privatebrain-actif-en-arrière-plan).

Si votre antivirus bloque l'installateur, écrivez-nous plutôt que de désactiver l'antivirus.

## Vérifier le téléchargement (facultatif)

Le fichier `SHA256SUMS.txt` de la release contient l'empreinte de l'installateur.

- **Windows (PowerShell)** : `Get-FileHash .\PrivateBrain_<version>_x64-setup.exe -Algorithm SHA256`

La valeur affichée doit être identique à celle de `SHA256SUMS.txt`.

## C'est fait ?

Passez à [Installer Ollama et les modèles](02-ollama-et-modeles.md). L'application peut rester
fermée pour l'instant.
