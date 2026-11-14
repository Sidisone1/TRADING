# Trading

Skills de trading pour Claude et résultats de scans du marché américain.

> **Avertissement** : outils éducatifs, pas des conseils financiers. Le day trading fait
> perdre de l'argent à la plupart des gens. Un scan liste des graphiques qui suivent une
> règle, pas des actions à acheter.

## Contenu

| Dossier | Contenu |
| --- | --- |
| `skills/` | Les 11 skills du pack *day-trader-skill* (scanner, news, entrée, sortie, simulation, budget, risque, ordres, alertes, résultats SEC, transactions du Congrès). |
| `scans/2026-11-13/` | Scan quotidien sur les clôtures du vendredi 13 novembre 2026 : `RESULTATS.md` (tableau lisible), `watchlist.json` (données brutes), `universe.txt` (liste des 5 932 actions). |

## Résumé du scan du 13 novembre 2026

5 932 actions récupérées (Yahoo, données gratuites et différées), 1 330 analysées après le
filtre de liquidité, **301 correspondances** :

| Configuration | Nombre | Exemples |
| --- | ---: | --- |
| Cassure du plus haut de clôture sur 20 jours | 107 | AAPL, BRK.B, LLY, COST, JNJ |
| Drapeau haussier | 101 | APP, MCD, GE, ABNB, LOW |
| Repasse au-dessus de la moyenne 20 jours | 58 | META, CBRS, KDP, SO, NU |
| Survendu (RSI sous 30) | 45 | NVDA, TEAM, AXON, FFIV, PBR |
| Rebond après survente | 33 | NOW, ALNY, AXON, PBR, CTVA |

## Installer les skills

```bash
cp -r skills/trader-* ~/.claude/skills/
```

Python 3.8 ou plus, rien à installer d'autre.

## Origine et licence

Les skills viennent de [github.com/Jakeschincariol/day-trader-skill](https://github.com/Jakeschincariol/day-trader-skill),
copyright (c) 2026 Jake Schincariol, sous licence MIT (voir `skills/LICENSE`). Copiés sans modification.
