<p align="center"><img src="https://raw.githubusercontent.com/wiki/tferrand71/kokuri-app/images/bande-developpement.webp" width="100%" alt="Sous le capot : du Python, un installateur, et pas de secret."></p>

Le code source est dans le dossier [`code`](https://github.com/tferrand71/kokuri-app/tree/main/code), sous licence GPL-3.0.

```powershell
py -m pip install --user -r requirements.txt
pyw pointage.py          # lancer l'appli
py test_rules.py         # lancer un test (idem pour les autres test_*.py)
```

## Organisation du code

| Fichier | Rôle |
|---|---|
| `pointage.py` | Application : icône, écoute de la session Windows |
| `pointage_core.py` | Règles de pointage, calculs, données |
| `pointage_api.py` | Actions de l'interface, textes et thème |
| `pointage_ui.py` | Fenêtre (Tkinter) |
| `pointage_update.py` | Mise à jour automatique, désactivée par défaut |
| `make-conditions-pdf.py` | Génère `CONDITIONS.pdf` |
| `icon.py` | Génère les icônes depuis le logo |
| `make-msi-ui.py`, `msi/` | Fenêtre d'installation |
| `test_*.py` | Tests, sans dépendance supplémentaire |

Le démarrage automatique garde l'identifiant interne `Pointage`, pour que les mises à jour remplacent bien les anciennes versions.

## Fabriquer l'installateur

Il faut WiX 3.14 dans `.outils\wix`, `python-3.12.x-embed-amd64.zip` dans `portable\dl\embed.zip`, et un `.venv` avec `requirements.txt`. Puis :

```powershell
.venv\Scripts\python.exe make-portable.py . Pointage Kokuri
.\make-kokuri-msi.ps1
```


