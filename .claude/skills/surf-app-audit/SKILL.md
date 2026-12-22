---
name: surf-app-audit
description: >
  Audit du code de "Should You Surf?" : score, verdict, conseils, unités, données API, erreurs
  silencieuses, UX mobile, performance. Utiliser quand Louis demande un audit, "trouve les bugs",
  "check tout", ou un sprint d'audit et de fixes.
---

# Audit Should You Surf?

L'audit produit un rapport, pas de code. Si Louis demande aussi les fixes, enchaîner sur une branche
une fois le rapport rendu, et garder son accord pour le merge dans `main`.

Lire `CLAUDE.md` et `docs/claude/scoring.md` d'abord : plusieurs comportements surprenants y sont
documentés comme voulus et ne sont pas des bugs.

## Où regarder
- Score et verdict : `app/v2/lib/prodScoring.js`, `verdict.js`, `coherence.js`
- Données : `app/v2/lib/realFetch.js`, `sharedFetch.js`, `metnoWind.js`, `app/api/wx/route.js`
- UI : `app/v2/components/` ; textes : `app/i18n.js` ; spots : `breaks.js`
- Tests : `tests/`

## Ce qui compte pour cette app
- Le score va de 0 à 100. Le tracer de la valeur API jusqu'à l'écran, unités comprises (m, ft, km/h).
- Un libellé flatteur sur un verdict prudent est un bug de sécurité. L'inverse est voulu.
- Heures dans le fuseau du spot, jamais celui du téléphone.
- Prévision périmée, champ null, API en panne : l'utilisateur doit le voir, pas un faux score.
- Lecture à 5h30 sur un téléphone en 4G : score et conseil visibles sans scroller.
- L'app est mondiale : signaler tout ce qui ne marche qu'à Perth.

## Rapport
Par problème : fichier:ligne, ce que vit le surfeur, sévérité (BLOQUANT, CALCUL, DEGRADE, UX, PERF,
SILENCIEUX), cause, fix proposé. Donner tous les problèmes trouvés avec un niveau de confiance, puis
le top 5. Dire ce qui a été vérifié en exécutant et ce qui est déduit de la lecture.
