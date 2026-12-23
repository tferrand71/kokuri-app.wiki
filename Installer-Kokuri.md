<p align="center"><img src="https://raw.githubusercontent.com/wiki/tferrand71/kokuri-app/images/bande-installer.webp" width="100%" alt="Bienvenue ! Un fichier à ouvrir, sans droits administrateur."></p>

Il vous faut un PC sous **Windows 11**. Comptez environ 60 Mo une fois installé, et rien d'autre à installer : tout est dans le fichier.

## En trois étapes

**1. Téléchargez** [`Kokuri.msi`](https://github.com/tferrand71/kokuri-app/releases/latest/download/Kokuri.msi) et ouvrez-le.

**2. Passez l'avertissement** s'il s'affiche : « Informations complémentaires », puis « Exécuter quand même ».

**3. Acceptez les conditions**, choisissez le dossier et validez.

<p align="center"><img src="https://raw.githubusercontent.com/tferrand71/kokuri-app/main/captures/installateur.png" width="560" alt="Première fenêtre de l'installation de Kokuri"></p>

> [!NOTE]
> L'avertissement apparaît parce que le fichier n'est pas signé : Windows ne connaît pas son éditeur. Vous pouvez comparer son empreinte SHA-256 avec celle de la [page des versions](https://github.com/tferrand71/kokuri-app/releases/latest).

> [!IMPORTANT]
> Sur un PC d'entreprise, demandez d'abord à votre service informatique.

<details>
<summary><b>Vérifier l'empreinte du fichier</b></summary>
<br>

Ouvrez PowerShell dans le dossier du fichier, puis tapez :

```powershell
Get-FileHash .\Kokuri.msi
```

Le résultat doit être identique à l'empreinte affichée sur la page des versions. Sinon, n'ouvrez pas le fichier.

</details>

---

<table width="100%"><tr><td width="50%"><a href="Home">← Accueil</a></td><td width="50%" align="right"><a href="Votre-premi%C3%A8re-journ%C3%A9e">Votre première journée →</a></td></tr></table>
