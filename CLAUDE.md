# CLAUDE.md — Should You Surf?

Contexte du projet. Le détail vit dans `docs/claude/`, à lire quand la tâche y touche.

---

## IDENTITÉ PROJET

- Nom produit : Should You Surf?
- Domaine prod : shouldyousurf.com (Vercel project "aussie-surf")
- Repo : github.com/louiscoplot-ui/Shouldyousurf
- Founder : Louis Coplot
- Pitch : surf check app — score 0-100 par heure, prévision 5j, verdict perso par niveau (first_timer → expert), 129 spots dans 23 pays + recherche libre

---

## STACK

- Next.js 14.2.35 + React 18.3.1 (App Router)
- Tests : vitest (`npm test`) — `tests/scoring.test.mjs` verrouille les invariants du moteur. OBLIGATOIRE avant push si tu touches au scoring.
- APIs : Open-Meteo Marine + Forecast (GFS/ICON) — gratuit, no key. **L'app ne gagne pas d'argent (confirmé par Louis 17/11) → tier gratuit non-commercial OK.** Si elle est un jour monétisée (pubs, abonnement, affiliation) : clé payante via `NEXT_PUBLIC_OPENMETEO_KEY`, le code bascule seul sur `customer-*`.
  - ⚠️ **Quota gratuit compté PAR SITE** (mesuré 17/11 : même requête, même IP → 200 sans Origin, 429 « Daily API request limit exceeded » avec Origin/Referer shouldyousurf.com). Le 16-17/11 il a sauté : plus de vent pour personne → données d'exemple partout (Bali, Perth).
  - ✅ **Cache partagé `/api/wx`** (PR #74, `app/v2/lib/sharedFetch.js`) : le navigateur passe par notre route, la réponse est partagée par le CDN Vercel (30 min prévisions, 6 h jours passés, 30 j altitude, stale 24 h). Un spot ≈ 48 appels/jour max quel que soit le nombre d'utilisateurs. Vérifié en prod : MISS puis HIT. Liste blanche d'hôtes. Échec → appel direct comme avant.
  - ⚠️ **PANNE 17→22/11 causée par ce cache** (PR #77/#78) : la route resservait la prévision du 17/11 (5 jours → s'arrête au 21/11) à TOUT LE MONDE → plus aucun jour futur + heures du 19-21 en double (courbe de marée en vrille). Deux causes empilées : (1) le **Data Cache de Next** gardait la réponse du `fetch` upstream (la route répondait `MISS` CDN avec des données de 5 jours) → `cache: "no-store"` + `fetchCache = "force-no-store"` dans `app/api/wx/route.js`, NE PAS RETIRER ; (2) URL de prévision identique chaque jour + `stale-while-revalidate` 24 h → paramètre `d` (tranche 30 min / 6 h, `cacheBucket` dans sharedFetch) + SWR 60 s. `realFetch` dédoublonne aussi les heures par timestamp. **Pour vérifier en prod** : appeler `/api/wx?u=<URL exacte de l'app>` et lire `hourly.time[0]` — doit être aujourd'hui.
  - ✅ **Secours vent MET Norway** (PR #73, `app/v2/lib/metnoWind.js`) si l'API vent Open-Meteo refuse : gratuit, CC BY 4.0 (crédit footer), mondial. Pas de rafales, pas de pluie, pas de jours passés en mode secours ; verdicts identiques (vérifié Dreamland).
  - Moins d'appels (PR #73) : spot sauvegardé restauré AVANT le premier fetch (avant : Trigg puis le vrai spot), cache < 10 min réutilisé, pas de retry sur 429.
  - Alternatives testées 17/11 : MET Norway Océan = Norvège seulement ; NOAA WW3 (ERDDAP) = mailles ~50 km, injoignable depuis la session. Rien de mieux qu'Open-Meteo Marine en gratuit mondial.
  - Open-Meteo est désormais JOIGNABLE depuis la session (17/11) : vérifier par une vraie requête plutôt que supposer.
- Analytics : PostHog, GA4 (`G-77RCEQZ2YS`) et Vercel Web Analytics. Les trois doivent honorer `?noanalytics=1`. Détails et quelle métrique lire : `docs/claude/analytics.md`.
- Microsoft Clarity : `NEXT_PUBLIC_CLARITY_ID` non set → script no-op, zéro donnée
- Hosting : Vercel auto-deploy depuis `main`

---

## REPO & BRANCHES

- `main` : prod, Vercel auto-déploie
- Travail sur une branche au nom court en anglais, puis PR vers `main`.

---

## ARCHITECTURE

### Routes
- `/` (`app/page.js`) : LA prod — wrapper thème (111 lignes) qui rend `MainScreen` v2 + sync `meta theme-color` iOS. Il n'y a plus de "v1" nulle part.
- `/v2` : redirect 308 permanent vers `/` (next.config.mjs). Ne pas y remettre de contenu.
- `app/robots.js` + `app/sitemap.js` : SEO natifs Next.

### Thème — appliqué EN 2 ENDROITS (obligatoire)
- `.v2-stage[data-theme="..."]` (wrapper React)
- `:root[data-theme="..."]` (documentElement, pour les portals comme ScoreSheet qui sortent de `.v2-stage`)

Si tu ajoutes un nouveau bloc theme, mets-le aux DEUX endroits.

### Scoring

Avant de toucher au score, au verdict, au vent, à la houle ou à `realFetch.js`, lire `docs/claude/scoring.md`
(mesures terrain, pistes déjà essayées puis rejetées). L'essentiel :
- Moteur unique `app/v2/lib/prodScoring.js`, 100% continu : des rampes, aucun palier dur.
- Le verdict se décide sur le vent MOYEN, jamais sur la rafale.
- `WIND_OFFSET_ENABLED` reste à `false`.
- Rater une bonne session est aussi grave que faire conduire pour rien.

### Fichiers UI clés (`app/v2/components/`)

- `MainScreen.jsx` (~850 lignes) — orchestrateur principal
  - `personalReason` useMemo : `pv` ← `getPersonalVerdict`, passé à `getPersonalAdviceKey`
  - `danger` useMemo : bandeau `.danger-banner` inline (learner + verdict no + hazard **PHYSIQUE**) — il n'y a PAS de composant DangerBanner.jsx séparé. ⚠️ Le vent SEUL ne déclenche pas le bandeau : `wind === "blown"` ne compte que si la taille n'est ni `too_small` ni `small`. Terrain 17/09 : bandeau rouge "Dangerous conditions" sur **0-2 ft**, des vagues minuscules. Du vent qui hache un pied de vague n'est pas dangereux, c'est mauvais — et le verdict SKIP le dit déjà. Crier au danger sur une journée inoffensive use l'alerte : le jour où elle sort sur un vrai rip, elle ne sera plus lue.
  - `currentHour` calculé dans le **fuseau du spot** (Intl + effectiveSpot.timezone), pas le device
  - **Lancement cache-first (SWR)** : seed avec le dernier payload LIVE (localStorage `surf-forecast-cache-<spotId>`, 24h max, re-étiqueté par date via `rehydrateCachedPayload`) → vraies données en ~1s, remplacées en silence par le fetch frais. Sans cache : seed mock en dataSource "loading" (bannière neutre, pas rouge) et le splash reste jusqu'au settle du premier fetch. Bannière ROUGE = uniquement échec sans cache ; échec avec cache = bannière douce `cached_banner`.
  - `window.__appReady = true` : au seed CACHE (vraies données à l'écran) OU au settle du premier fetch — jamais sur le mock nu. Kill-switch layout.js 20s > timeout fetch 15s ; plafond du poller splash 16s.
  - fetch avec AbortController (timeout 15s annule vraiment) ; badge "UPDATED X AGO" dérivé de lastFetchAt (l'âge du cache est honnête, format M puis H)
  - resync jour par `dateStr` via `pickedDateRef` au swap de payload
  - analytics spot gardées par `spotEffectRanRef`/`restoredSpotRef` (pas de tracking au mount/restore)
- `HourlyList.jsx` — Cards mode + List mode. Props `isToday`/`isPastDay` conditionnent le dimming "past". PAS de `key={level}` (reset le viewMode). **Prop `t` obligatoire** : les 10 libellés de cet écran (Swell/Wind/Tide/Air/Water/Current/Daylight/Hourly/Cards/List) étaient **en dur en anglais** alors que c'est l'écran que tout le monde regarde — 10 langues sur 12 le lisaient en anglais. Passent maintenant par le helper local `L(key, en)`, **avec repli anglais explicite** : sans `t`, ou sur une clé absente, on réaffiche l'anglais, jamais une clé brute. Même mécanisme dans `BestWindow`. **Le vent affiché = LE VENT MOYEN, un seul chiffre** (`windLabel`). ⚠️ Ne pas remettre de fourchette ni de note "gusts" à côté. La fourchette `10–40` a été essayée et retirée sur retour terrain direct : *"on voit bien que le vent est à 10 km/h mais de temps en temps rafale, ça fausse tout, on a besoin juste du vent global"*. Un facteur 3.3 décrit quelques bourrasques isolées dans une heure de calme ; l'afficher à côté de la moyenne pousse à lire le gros chiffre et à renoncer à une bonne session. Utilisé aux TROIS endroits où le vent apparaît (panneau cards, ligne liste, ligne dépliée) — sinon les vues se contredisent. Pourquoi : `windGustKn` était fetché depuis toujours mais ne vivait que dans StickyInfoBar, cachée par CSS dans les 2 modes → invisible en prod. Un soir à 10 de moyenne avec des bourrasques à 22, personne sur la plage ne reconnaît "10 km/h", et c'est l'app qui a tort. Une note discrète à côté (`G23`) ne suffisait pas : illisible, et ça présentait encore la moyenne comme LA valeur. ⚠️ Ne pas revenir à un chiffre unique.
- `ScoreSheet.jsx` — modale "How this score is built", **portalée sur `document.body`** → sort du `.v2-stage` → besoin de `:root[data-theme]`
- `LevelMatrix.jsx` — verdict par niveau en bas, GO/MAYBE/SKIP, utilise `getPersonalVerdict` directement
- `PwaInstallPrompt.jsx` — bannière install
- `v2.css` (~2000+ lignes) — tous les styles v2 + **5 thèmes** (terracotta, burgundy, nocturnal, oceanic, forest — "sand" n'existe pas)
- ⚠️ CSS : `.wrap.hly-cardmode-active` et `.wrap:has(.hly--list-mode)` replient StickyInfoBar/`.C` et DrivingChips/`.drv` dans les DEUX modes. C'est VOULU : leur contenu a déménagé dans `.hly-cpanel`. Décision produit toujours en attente pour ces deux-là (réintégrer ou supprimer).
  - ✅ **`.best` (BestWindow) est RALLUMÉ dans les deux modes.** Il était replié par **dommage collatéral** : balayé avec `.C` et `.drv` alors qu'il n'a **aucun remplaçant** dans `.hly-cpanel`. Résultat, l'app ne disait plus **à quelle heure y aller aujourd'hui** — la question qu'elle est censée trancher. Si tu veux le rereplier c'est une ligne, mais fais-le en connaissance de cause.

### Lib (`app/lib/`)
- `versionCheck.js` — heartbeat 20s, force reload sur deploy. `visibilitychange` déclenche check sans seuil.
- `analytics.js` — wrapper PostHog + Clarity (no-op si scripts pas chargés)

### Cache-bust auto-update
- `next.config.mjs` : header `cache-control: no-store` sur `/version.json`
- `versionCheck.js` : poll 20s + cache-buster `?t=` + `visibilitychange`

---

## DÉCISIONS À NE PAS DÉFAIRE

⚠️ **Score honnête, pas de floor artificiel**
Première itération avait floor=39 pour MAYBE → tuait la résolution. Conserver SEULEMENT le ceiling (≤29 SKIP, ≤59 MAYBE).

⚠️ **Les plafonds de bande sont CALÉS SUR LES LIBELLÉS de `SCORE_SCALE`, pas sur des nombres ronds**
MAYBE ≤ 59 = haut de "Good" ; SKIP ≤ 29 = haut de "Poor". Avant : MAYBE plafonnait à 70 alors que "excellent" démarre à 60 → un MAYBE s'affichait **"Excellent"** en gros vert pendant que le conseil dessous disait "the main break isn't for you today — too big". Une beginner a conduit 40 min et s'est retrouvée dans des conditions au-dessus de sa tête : elle a lu le titre, pas le conseil. Si tu touches à `SCORE_SCALE`, re-cale `BAND_MAPS` dans la foulée — le test "un verdict ne peut jamais être contredit par le libellé du score" échouera sinon.

⚠️ **L'inverse (score bas + verdict optimiste) est VOULU, ne pas le "corriger" avec un floor**
"Poor 26 + GO" pour un first_timer sur 0.8 ft clean = correct : les conditions sont objectivement mauvaises, la session reste bonne pour LUI. Seul le sens dangereux (libellé flatteur sur un verdict prudent) est un bug.

⚠️ **Label perso = `getPersonalVerdict()` direct, jamais dérivé du score**
Score et label sont 2 dimensions distinctes. "Poor 31 + MAYBE" pour un early_int sur small clean = correct. Ne pas re-coupler.

⚠️ **`getPersonalAdviceKey` reçoit le verdict en param explicite**
Toujours passer `pv` depuis MainScreen. Évite le drift si quelqu'un modifie un seul des deux chemins.

⚠️ **ScoreSheet portalé → `:root[data-theme]` est OBLIGATOIRE**
Sinon le sheet hérite des vars sand par défaut (deep teal #1a3d3a) et devient invisible en nocturnal.

⚠️ **Header `cache-control: no-store` sur `/version.json`**
Le heartbeat cache-bust avec `?t=`, mais le header est la ceinture-bretelle au cas où le CDN ignore le query string.

⚠️ **CSS inline de layout.js : `dangerouslySetInnerHTML` OBLIGATOIRE**
Un enfant texte de `<style>` est échappé par React côté serveur (`'Geist'` → `&#x27;`) alors que le navigateur parse le raw text → mismatch d'hydratation garanti → React jetait TOUT le HTML serveur à chaque load (#425/#418/#423). Ne jamais revenir à `<style>{`...`}</style>`, et pas de `<tag>` dans les commentaires CSS.

⚠️ **Typography : axe SOFT n'existe pas sur Bricolage Grotesque**
Tous les `font-variation-settings: "SOFT" X, "opsz" Y` ont été cleanés → `"opsz" 96` seulement. Si réintroduit par accident : silencieusement ignoré.

⚠️ **Nocturnal theme override `!important` sur 6 sélecteurs** (cards mode + list mode parité) pour forcer cream brillant `#f5efe0`. Cherche `v2-stage[data-theme="nocturnal"] .hly-cp-face-conv` dans `v2.css`.

⚠️ **Inside-reform branch learner — courant dangereux ou vent blown = SKIP**
`getPersonalVerdict` `hasInsideReform` :
- Courant `strong` → MAYBE au mieux pour tous les learners (seuil 0.28 m/s, 0.40 pour early_int). `dangerous` (0.56) → `no` pour tous.
- `wind === "blown"` → return "no"
- `size === "too_small" && level === "early_int"` → return "no"
Tips : `dangerous` → `tip_<level>_current` ; `strong` sur vent clean → `tip_<level>_current_caution`.

---

## RÈGLES DE TRAVAIL

### ⚠️ L'APP EST MONDIALE — règle n°0

**129 spots, 23 pays** (111 historiques + 18 ajoutés le 29/09, cf. commentaire en tête du bloc dans `breaks.js` : coordonnées vérifiées OSM, `offshoreWindDir` mesuré sur la côte, `idealSwellDir` estimé depuis les voisins) (AU ID FR PT ES US MX CR BR NZ PF ZA MA LK MV IE GB NI PE EC FJ PH JP) **plus la recherche libre sur n'importe quelle plage du monde.**

Conséquence sur toute décision technique : **rien ne doit dépendre d'un point fixe.** Une station d'observation, une bouée, une table codée en dur pour un spot, un modèle météo régional — tout ça couvre UN endroit et n'existe pas ailleurs. Cette piste a été explorée pour le vent (stations BoM) puis abandonnée : elle ne passe pas l'échelle, et elle ne répond même pas au besoin (« les bonnes conditions à chaque changement de plage, pas juste Trigg »).

Ce qui a le droit d'exister :
- **PAR SPOT, dérivé des coordonnées** : `idealSwellDir` / `offshoreWindDir` / `idealTide` (renseignés **129/129** ; pour les 18 ajouts du 29/09, `idealTide` = "mid" par défaut, non vérifié terrain), inférés pour un spot libre via `probeOffshoreBearing` + `inferSpotProfile`. Open-Meteo répond par coordonnées partout.
- **PHYSIQUE et universel** : facteur de rafale plausible, repères de surface, conversion houle→face. Ça vaut à Trigg comme à Pipeline.

Une observation locale sert à **valider** un seuil physique. Jamais de source de production.

### ⚠️ VÉRIFIER AVANT D'AFFIRMER — règle n°1

Quatre régressions poussées en PROD sur ce chantier vent, toutes la même faute :
**une hypothèse présentée comme un fait, jamais vérifiée.**

| affirmé | réalité |
|---|---|
| "l'API renvoie le centre de cellule, décaler le point va marcher" | les 4 points rendaient la MÊME cellule — fix inutile, quota doublé |
| "comparer les coordonnées prouve qu'on a changé de cellule" | critère faux, le fix ne mordait pas |
| "la rafale explique le ressenti, mettons-la dans le verdict" | faisait rendre SKIP sur une session en cours |
| "la station BoM la plus proche de Trigg est le WMO 94615" | c'est Gooseberry Hill, dans les collines, 35 km à l'est |

Avant d'écrire un chiffre, un identifiant, un nom de station, un endpoint ou
un comportement d'API dans du code OU dans une réponse :
1. **Est-ce que je l'ai vérifié, ou est-ce que je le déduis ?**
2. Si déduit : le DIRE explicitement ("je suppose que…, je ne peux pas le
   vérifier depuis cette session"), et ne PAS le pousser en prod comme un fait.
3. Open-Meteo est joignable depuis la session : vérifier par une vraie requête.
   Pour le BoM ou toute API injoignable, le dire et traiter le chiffre comme une hypothèse.
4. Un identifiant précis (WMO, code station, route d'API) ne s'invente jamais.
   Sans source, donner la page qui les liste et dire qu'on ne peut pas vérifier.

Une vérification de 30 secondes vaut mieux qu'une journée de déduction, et
surtout mieux qu'un aller-retour de plus imposé à Louis.

### Process strict
1. Édite le code
1bis. ⚠️ **Scoring ou verdict touché → BUMPER `CACHE_V` dans realFetch.js.** Le payload en cache porte les `hour.score` / `faceFt` / `dom` DÉJÀ CALCULÉS. Sans bump, l'app resserre pendant 24 h des verdicts que le code ne produit plus. Cas terrain 17/09 : écran "SKIP · 22 Poor · DANGEROUS" + fourchette de vent, alors que le moteur déployé rendait "OK · 44 Fair" sans fourchette sur les mêmes données — les fixes étaient en prod, le cache les masquait. Verrouillé par `tests/cache.test.mjs`.
2. `npm test` (obligatoire si scoring touché), `npm run lint:undef` puis `npm run build` pour vérifier

⚠️ `npm run build` NE DÉTECTE PAS une variable supprimée mais encore utilisée dans le JSX.
Les composants v2 ne sont jamais rendus pendant la génération statique (le splash occupe
l'écran tant que `payload` est null), donc un `ReferenceError` dans StickyInfoBar/HourlyList
passe le build et ne casse qu'en prod, à l'écran de l'utilisateur — page blanche
"Application error: a client-side exception has occurred". C'est arrivé le 27/07 (variable
`faceM` retirée d'un calcul mais toujours lue dans le rendu). `npm run lint:undef` attrape
exactement ça : à lancer avant tout push touchant un composant.
3. `public/version.json` est gitignoré (build artifact, régénéré par gen-version) — plus de `git restore` nécessaire
4. `git add` les fichiers spécifiques (pas `-A`)
5. Commit avec body clair sur le POURQUOI
6. Pousser la branche et ouvrir la PR. Donner à Louis : le changement, la raison, le risque, comment vérifier, comment revenir en arrière.
7. Merger dans `main` (= mise en prod) seulement après son oui, puis aligner le local.

### Style commit
Préfixes : `fix:` `feat:` `perf:` `ux:` `sec:` `chore:` `verdict:` `scoring:` `ui:` `pwa:` `auto-update:` `typography:`
Body explique le POURQUOI, pas le quoi. Messages et branches en anglais, identité Git normale de Louis.

### Communication avec Louis
- Français, direct, concret
- Pas d'em-dashes excessifs
- Après un changement de code : fichiers touchés, circulation des données, comment tester, ce qui pourrait casser, un concept à retenir, puis demander à Louis de reformuler
- Pas de blabla, va au point
- Montre les diffs avant push
- Explique le POURQUOI avant le QUOI
- Carte blanche : ne pas demander pour des micro-décisions, mais 2 lignes de plan avant de toucher au scoring

---

## ÉTAT ACTUEL (mis à jour au sprint réparation 2026-07, cf. docs/AUDIT-PLATFORM-2026-07.md)

- Tracking PostHog complet + Session Replay actif (events spot/custom gardés contre l'inflation au mount)
- Auto-update 20s + visibilitychange ; kill-switch layout.js à 20s, `__appReady` posé sur vraies données ou à la fin du premier fetch, jamais sur le mock
- Cohérence score/label/tip à 100% (single source = `getPersonalVerdict`, partition dominante partagée score↔verdict↔display)
- scoreV2 : + gustMult/chopMult (hors clamp) + houle secondaire (blend bi-partition) + atténuation par spot + 100% continu (sprint fixes-calculs 2026-07)
- Face height : rampe continue 0.4-0.8m sur hauteur atténuée, honest sous 0.4m, `faceFtLow` peut être 0
- Timezone : currentHour/Today/dimming/axe marée/sunrise-sunset tous en heure SPOT
- Lancement : cache-first SWR (dernières vraies données instantanées) ; splash-jusqu'aux-données sinon ; plus jamais de mock+bannière rouge pendant un simple chargement (c'était vécu comme "l'app est cassée")
- Mock : dates générées du jour, banner traduit (12 langues), badge UPDATED masqué, scores mock jamais présentés comme frais — n'apparaît qu'après échec réel sans cache
- DangerBanner learners re-porté (inline MainScreen + `.danger-banner` CSS)
- Notifications locales via `registration.showNotification` (Android/iOS PWA ok)
- SEO : metadataBase + OG/Twitter + robots.txt + sitemap.xml + redirect /v2→/ + headers sécurité
- Tests vitest : `tests/scoring.test.mjs` (109 cas, dont 11 cas terrain) — invariants verdict/ceilings/grille/NaN + continuité + dominante + sécurité ; `tests/wind-sample.test.mjs` (43 cas) — géométrie du point vent, sélection de la cellule la plus proche qui sort vraiment de la terre, garde-fous du recollage mer/spot
- **Cas terrain verrouillés** (`describe("cas terrain Trigg")` dans scoring.test.mjs) : 11 tests sur des journées réellement vécues par Louis, qui encadrent le moteur par les DEUX bouts. **Jeudi 10/09 aprem** (5-7 km/h, 1-3 ft, "super top") → beginner doit rendre GO + score ≥ 60 : c'est le contre-exemple qui interdit de sur-resserrer, les après-midi sans vent existent. **Lundi 14/09 17h** (1.3 m/11 s, SE cross-shore, 2-4 ft, très venteux, trajet pour rien) → beginner doit rendre SKIP dès 15 km/h, et le libellé ne doit pas flatter. ⚠️ Si un de ces tests casse, ce n'est PAS le test qu'il faut ajuster : c'est que le moteur s'est remis à mentir sur une journée dont on connaît la réponse. **SAUF** si le test encodait un SEUIL INTERNE au lieu d'un fait observé — piège réel : le cas du 14/09 exigeait SKIP « dès 15 km/h » alors que le témoignage disait « au moins 20 ». Le 15 venait du plafond de l'époque, recopié dans le test, et il a bloqué une correction légitime. **Un cas terrain ne contient QUE la mesure ou le témoignage, jamais un réglage du moteur.** Ajouter un cas ici à chaque fois que Louis remonte une session du terrain.
- `early_int` zone min : 1.5 ft ; `early_int + too_small` → SKIP

### Bugs identifiés non fixés
- `early_int` sur reef break avec 3-4ft clean retourne GO. Louis : "il sait ce qu'il fait, on garde" — DON'T FIX sauf demande explicite.
- Strings UI hardcodées EN restantes (chips, LevelMatrix reasons, ScoreSheet notes, session notes). ✅ **Les 10 libellés de `HourlyList` + les 3 de `BestWindow` sont traduits dans les 12 langues** (clés `lbl_*`, `best_*`). ⚠️ Ces traductions n'ont **pas été relues par des natifs** : le repli anglais de `getT` protège, mais si un libellé choque, c'est une ligne dans `app/i18n.js`. Les clés safety (danger_banner, footer_disclaimer, mock_banner) SONT traduites partout.
- StickyInfoBar / DrivingChips cachés par CSS dans les 2 modes (décision produit en attente). BestWindow, lui, est rallumé.
- **surfer.mp4 : 5.3 MB, 80 % de `/public`.** ✅ Il n'est plus en `preload="auto"` avec un `src` en dur : le `src` est posé par un script inline qui **saute le chargement** si `navigator.connection` signale `saveData` ou un réseau `slow-2g`/`2g`/`3g`. ⚠️ **Safari/iOS n'expose pas `navigator.connection`** → sur iPhone le comportement est inchangé, la vidéo se charge. Le vrai fix reste le ré-encodage (~1.5 MB), impossible ici : **pas de ffmpeg dans l'env de session (vérifié, pas déduit)**. Commande à lancer en local : `ffmpeg -i surfer.mp4 -vf scale=-2:720 -c:v libx264 -crf 30 -preset slow -an -movflags +faststart surfer.mp4`.

### Niveau / spots / langues
- 6 niveaux : `first_timer`, `beginner`, `early_int`, `intermediate`, `advanced`, `expert`
- Spot par défaut : Trigg Beach (Perth, WA, beach break)
- 12 langues : en, fr, es, pt, de, it, nl, ja, id, ru, zh, ko (EN+FR ont les tips spécifiques par niveau)
- Verdict colors : `yes` = `#16a34a` vert, `ok` = `#ea580c` orange, `no` = `#dc2626` rouge

---

Fin du fichier CLAUDE.md.
