<p align="center"><img src="https://raw.githubusercontent.com/wiki/tferrand71/kokuri-app/images/bande-importer.webp" width="100%" alt="Vos heures, où vous voulez : un calendrier en entrée, un CSV en sortie."></p>

Tout se passe dans les <kbd>Archives</kbd>.

```mermaid
flowchart LR
    I[Emploi du temps .ics] --> K((Kokuri))
    E[Export CSV de Kokuri] --> K
    K --> T[Fichier CSV pour Excel]
```

## Un emploi du temps `.ics`

Cliquez sur <kbd>Importer CSV / .ics…</kbd> Chaque jour qui contient un cours passe en « En cours ».

- Les jours déjà pointés au bureau ne changent pas.
- Les événements sur la journée entière sont ignorés.

## Un fichier CSV de Kokuri

Le même bouton relit un export de Kokuri, par exemple après un changement de PC.

> [!WARNING]
> Vos réglages ne sont pas dans ce fichier : notez-les avant de changer de PC.

## Exporter

Choisissez un mois ou « Tous », puis cliquez sur <kbd>Exporter CSV</kbd>. Le fichier s'ouvre dans Excel ou un autre tableur, et se termine par les totaux.

---

<table width="100%"><tr><td width="50%"><a href="Cours-cong%C3%A9s-formation">← Cours, congés, formation</a></td><td width="50%" align="right"><a href="R%C3%A9gler-Kokuri">Régler Kokuri →</a></td></tr></table>
