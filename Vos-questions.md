<p align="center"><img src="https://raw.githubusercontent.com/wiki/tferrand71/kokuri-app/images/bande-questions.webp" width="100%" alt="Des réponses courtes : vos données, le pointage et l'installation."></p>

Cliquez sur une question pour lire la réponse.

## Vos données

<details>
<summary><b>Qu'est-ce que Kokuri enregistre ?</b></summary>
<br>

Vos horaires, le statut de vos journées, vos réglages, y compris le salaire si vous l'indiquez, et un journal technique.

</details>

<details>
<summary><b>Où sont mes pointages ?</b></summary>
<br>

Sur votre PC, dans `%APPDATA%\Kokuri`, avec une copie de sauvegarde pour chacun des 7 derniers jours d'utilisation. Ces fichiers ne sont pas chiffrés.

</details>

<details>
<summary><b>Mon employeur voit-il mes heures ?</b></summary>
<br>

Kokuri n'envoie rien à personne. En revanche, sur un PC d'entreprise, un administrateur peut avoir accès aux fichiers de l'ordinateur.

</details>

<details>
<summary><b>Kokuri se connecte-t-il à Internet ?</b></summary>
<br>

Pas par défaut. Si vous activez la [mise à jour automatique](Mettre-à-jour-désinstaller), il interroge GitHub une fois par jour et y télécharge les nouvelles versions. Vos pointages ne sont jamais envoyés.

</details>

<details>
<summary><b>Kokuri surveille-t-il ce que je fais ?</b></summary>
<br>

Non. Il réagit à l'ouverture, au verrouillage, à la fermeture et à la mise en veille de la session. Il ne lit ni votre clavier, ni votre écran, ni vos fichiers, sauf ceux que vous choisissez d'importer.

</details>

## Le pointage

<details>
<summary><b>J'ai oublié de verrouiller mon PC à midi</b></summary>
<br>

La pause n'est pas détectée. [Ajoutez-la](Corriger-une-heure) avec <kbd>Modifier…</kbd> Si la journée dure plus de 6 heures sans pause, Kokuri la signale dans les archives.

</details>

<details>
<summary><b>Les pauses café sont-elles déduites ?</b></summary>
<br>

Non, par défaut. Si vous le souhaitez, indiquez une durée dans les Réglages : tout verrouillage au moins aussi long hors de midi sera déduit.

</details>

<details>
<summary><b>Est-ce que ça marche en télétravail ?</b></summary>
<br>

Oui, si Kokuri est installé sur le PC que vous utilisez. Il suit la session de ce PC, où que vous soyez.

</details>

<details>
<summary><b>Et si j'utilise deux PC ?</b></summary>
<br>

Chaque PC garde ses propres pointages. Kokuri ne les synchronise pas.

</details>

<details>
<summary><b>Je note déjà mes heures dans Excel, qu'est-ce que ça change ?</b></summary>
<br>

Vous n'avez plus à y penser : Kokuri pointe tout seul, même les jours où vous auriez oublié de remplir votre tableau.

Il ne reprend pas un tableau existant, mais vous pouvez ajouter vos anciennes journées à la main dans les Archives, et tout exporter dans un tableau Excel.

</details>

<details>
<summary><b>Kokuri remplace-t-il la badgeuse ?</b></summary>
<br>

Non. C'est un outil personnel pour suivre vos heures. Le décompte de votre employeur reste la référence.

</details>

## L'installation

<details>
<summary><b>Pourquoi Windows affiche-t-il un avertissement ?</b></summary>
<br>

Le fichier n'est pas signé, donc Windows ne connaît pas son éditeur. Vous pouvez [vérifier son empreinte](Installer-Kokuri) avant de l'ouvrir.

</details>

<details>
<summary><b>L'installation est bloquée sur mon PC de travail</b></summary>
<br>

Votre entreprise peut limiter les logiciels autorisés. Demandez à votre service informatique.

</details>

<details>
<summary><b>Existe-t-il une version Mac ou Linux ?</b></summary>
<br>

Non. Kokuri s'appuie sur la session Windows.

</details>

<details>
<summary><b>Kokuri est-il vraiment gratuit ?</b></summary>
<br>

Oui, sans publicité. C'est aussi un logiciel libre, sous licence [GPL-3.0](https://github.com/tferrand71/kokuri-app/blob/main/LICENSE) : vous pouvez l'étudier, le modifier et le redistribuer.

</details>

---

<table width="100%"><tr><td width="50%"><a href="Mettre-%C3%A0-jour-d%C3%A9sinstaller">← Mettre à jour, désinstaller</a></td><td width="50%" align="right"><a href="Home">Accueil →</a></td></tr></table>
