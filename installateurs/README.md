# Installateurs

Les installateurs **ne sont pas** dans ce dossier : ils sont trop volumineux pour un dépôt Git
(l'installateur Windows fait environ 570 Mo ; GitHub refuse les fichiers de plus de 100 Mo).

👉 Téléchargez-les dans **[Releases](https://github.com/RichardSSoto/PrivateBrain/releases/latest)**,
puis suivez [Installer l'application](../docs/01-installer.md).

---

## Pour l'équipe : publier une version

Seule la version **Windows** est produite pour cette étude.

1. Générer l'installateur dans le dépôt de l'application :
   `powershell -ExecutionPolicy Bypass -File .\scripts\build-windows.ps1`
   (fichier produit : `PrivateBrain_<version>_x64-setup.exe`, dossier `bundle\nsis`).
2. Copier le fichier dans ce dossier (les `.exe` sont ignorés par Git).
3. Calculer les empreintes (PowerShell, dans ce dossier) :

   ```powershell
   Get-ChildItem PrivateBrain_* | ForEach-Object {
     "{0}  {1}" -f (Get-FileHash $_ -Algorithm SHA256).Hash.ToLower(), $_.Name
   } | Set-Content SHA256SUMS.txt -Encoding ascii
   ```

4. Créer la release (dans ce dépôt, avec [GitHub CLI](https://cli.github.com/)), puis envoyer les
   fichiers un par un (si l'envoi de l'installateur est interrompu, relancez la même commande ;
   `--clobber` remplace le fichier partiel) :

   ```powershell
   gh release create v<version> --repo RichardSSoto/PrivateBrain --title "PrivateBrain <version> (étude)" --notes "Version gelée pour l'étude. Windows 10/11 64 bits. Voir README pour l'installation."
   gh release upload v<version> SHA256SUMS.txt --repo RichardSSoto/PrivateBrain --clobber
   gh release upload v<version> PrivateBrain_<version>_x64-setup.exe --repo RichardSSoto/PrivateBrain --clobber
   ```

   Ou sur github.com : **Releases → Draft a new release**, glisser les fichiers dans *Assets*.

**Une seule version pour toute l'étude principale** : ne remplacez pas les fichiers d'une release
en cours d'étude. Si une correction est inévitable, publiez une nouvelle version et notez la
version utilisée par chaque participant.
