<p align="center"><img src="https://raw.githubusercontent.com/wiki/tferrand71/kokuri-app/images/bande-mise-a-jour.webp" width="100%" alt="Toujours à l'heure : automatiquement ou à la main, vos pointages restent."></p>

## Automatiquement

Dans les [Réglages](Régler-Kokuri), cochez **« Mettre à jour automatiquement »**, puis enregistrez.

```mermaid
flowchart LR
    A[Une fois par jour] --> B{{Nouvelle version ?}}
    B -->|non| F[À demain]
    B -->|oui| C[Téléchargement et vérification]
    C --> D[Installation, fenêtre fermée]
    D --> E[Kokuri se relance]
```

Le tout prend moins d'une minute, et vos pointages ne changent pas. Si l'installation échoue, l'ancienne version revient et Kokuri vous prévient.

> [!NOTE]
> Cette option est la seule qui connecte Kokuri à Internet. Il contacte GitHub, sans rien envoyer de vos pointages.

## À la main

1. Quittez Kokuri : clic droit sur le réveil.
2. Ouvrez le nouveau [`Kokuri.msi`](https://github.com/tferrand71/kokuri-app/releases/latest/download/Kokuri.msi).

Vos pointages et vos réglages sont conservés.

## Désinstaller

Passez par les applications installées, dans les Paramètres de Windows.

> [!CAUTION]
> Vos données restent sur le PC. Pour tout effacer, supprimez aussi le dossier `%APPDATA%\Kokuri`. Vos pointages seront alors perdus : [exportez-les](Importer-et-exporter) d'abord si vous y tenez.

---

<table width="100%"><tr><td width="50%"><a href="R%C3%A9gler-Kokuri">← Régler Kokuri</a></td><td width="50%" align="right"><a href="Vos-questions">Vos questions →</a></td></tr></table>
