<p align="center"><img src="https://raw.githubusercontent.com/wiki/tferrand71/kokuri-app/images/bande-regles.webp" width="100%" alt="Déjeuner ou pause café ? Kokuri regarde l'heure du verrouillage."></p>

<p align="center"><img src="https://raw.githubusercontent.com/wiki/tferrand71/kokuri-app/images/journee.webp" width="100%" alt="Une journée type : arrivée à 8 h 02 à l'ouverture de la session, café à 10 h 14 non déduit, pause à 12 h 04 au verrouillage, reprise à 13 h 01 au déverrouillage, départ à 17 h 12 au dernier verrouillage"></p>

## Les règles

| Pointage | Ce que Kokuri retient |
|---|---|
| **Arrivée** | La première ouverture de session ou le premier déverrouillage de la journée, même si Kokuri démarre un peu après |
| **Pause** | Un verrouillage entre 11 h 30 et 13 h 30, d'au moins 10 minutes |
| **Reprise** | Le déverrouillage qui suit. Plusieurs allers-retours à midi comptent comme une seule pause |
| **Départ** | Le dernier verrouillage après 16 h 30, ou l'arrêt du PC |

## Vous verrouillez votre PC : que se passe-t-il ?

```mermaid
flowchart LR
    V([Vous verrouillez]) --> H{{Quelle heure ?}}
    H -->|"11 h 30 à 13 h 30"| D{{Plus de 10 min ?}}
    D -->|oui| P[Pause déjeuner déduite]
    D -->|non| R[Rien ne change]
    H -->|"après 16 h 30"| S[Départ, sauf si vous revenez]
    H -->|autre moment| R
```

Ces horaires se changent [dans les Réglages](Régler-Kokuri).

> [!NOTE]
> **Les autres pauses ne sont pas déduites**, sauf si vous choisissez dans les Réglages une durée à partir de laquelle les compter.

<details>
<summary><b>Et si le PC se met en veille ou s'éteint d'un coup ?</b></summary>
<br>

La mise en veille compte comme un verrouillage.

Après une coupure brutale, Kokuri reprend la dernière heure connue. Il la note chaque minute.

</details>

---

<table width="100%"><tr><td width="50%"><a href="Votre-premi%C3%A8re-journ%C3%A9e">← Votre première journée</a></td><td width="50%" align="right"><a href="Corriger-une-heure">Corriger une heure →</a></td></tr></table>
