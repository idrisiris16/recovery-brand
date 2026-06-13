# Section Architecture — APEX RECOVER

## Philosophie d'Architecture

Chaque section doit avoir **un seul objectif conversion**. Si une section essaie de faire deux choses, elle en fait zéro bien. Construire la page comme un entonnoir : Attention → Intérêt → Désir → Action.

---

## HOMEPAGE — Architecture Complète

### NAV (Sticky)
```
[Logo APEX]                 [Products] [Protocol] [About] [Blog]     [SHOP NOW →]

→ Background transparent sur hero, devient #1C1C1E au scroll
→ CTA "SHOP NOW" toujours visible — couleur APEX GREEN
→ Panier avec compteur
→ Mobile : hamburger menu avec full-screen overlay
```

---

### SECTION 1 — HERO (Above the fold)
**Objectif :** Stopper le scroll. Capturer l'attention. Déclencher l'intérêt.

```
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  [VIDÉO/IMAGE FULL WIDTH — athlète effort intense]      │
│  [Overlay gradient bas vers haut — #0A0A0A]             │
│                                                         │
│                                                         │
│     TU T'ENTRAÎNES DUR.                                 │  ← DISPLAY FONT
│     TU RÉCUPÈRES COMME TOUT LE MONDE.                   │  ← DISPLAY FONT
│     C'EST POUR ÇA QUE TU STAGNES.                       │  ← DISPLAY FONT
│                                                         │
│     Le premier protocole de récupération 24H            │  ← BODY LARGE
│     cliniquement dosé, pour athlètes sérieux.           │
│                                                         │
│     [DÉCOUVRIR LE PROTOCOLE →]    [Voir la Formule]     │  ← CTAs
│                                                         │
│  ★★★★★ 4.9 · 2847 Rebuilders · Fabriqué en France      │  ← Trust bar
└─────────────────────────────────────────────────────────┘

Specs :
- Vidéo : autoplay muted, loop, <5MB, hero.mp4 + hero.webm
- Image fallback pour mobile data-saver
- LCP target : <2.5s
- Hero height : 100vh desktop, 85vh mobile
```

---

### SECTION 2 — SOCIAL PROOF BAR
**Objectif :** Crédibilité immédiate. Réduire l'anxiété.

```
┌────────┬────────────────┬────────────┬──────────────┬────────────┐
│ 4.9★   │ 2 847+         │ Fabriqué   │ 0 Proprietary│ 30 Jours   │
│ 1800+  │ Rebuilders     │ en France  │ Blend        │ Garanti    │
│ Avis   │ actifs         │            │              │            │
└────────┴────────────────┴────────────┴──────────────┴────────────┘

→ Fond #1C1C1E, icons simples, chiffres en vert APEX
→ Défilement automatique sur mobile (swipeable)
→ Chiffres animés au premier scroll (count-up animation)
```

---

### SECTION 3 — LE PROBLÈME
**Objectif :** Éducation + identification. "Il parle de moi."

```
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  POURQUOI TU RÉCUPÈRES LENTEMENT                        │  ← H1 APEX
│  (Et ce que tu peux faire dès ce soir)                  │  ← H3 Inter
│                                                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │  ① CORTISOL  │  │ ② CATABOLISME│  │  ③ SYSTÈME   │  │
│  │  POST-EFFORT │  │  MUSCULAIRE  │  │   NERVEUX    │  │
│  │              │  │              │  │              │  │
│  │ Monte à +200%│  │ Tes fibres   │  │ Épuisement   │  │
│  │ après une    │  │ micro-       │  │ neural =     │  │
│  │ séance. Inhibe  déchirées      │  │ force réduite│  │
│  │ la testos 6H │  │ attendent    │  │ même si      │  │
│  │              │  │ les bons     │  │ muscles OK   │  │
│  │              │  │ matériaux    │  │              │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
│                                                         │
│  "La plupart des compléments adressent au mieux         │
│   le point 2. APEX adresse les trois."                  │
│                                                         │
└─────────────────────────────────────────────────────────┘

→ Cards #1C1C1E avec bordure subtile
→ Chiffres en vert apex sur les stats
→ Animation reveal au scroll (fade-up, stagger 100ms)
```

---

### SECTION 4 — PRODUIT HÉROS
**Objectif :** Désir + premier CTA direct.

```
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  [IMAGE PRODUIT 3D]          APEX REBUILD               │
│  [rotative ou hero shot]                                │
│                              Post-Workout Récupération  │
│                              Avancée                    │
│                                                         │
│                              ★★★★★ 4.9 (1247 avis)      │
│                                                         │
│                              ✓ HMB 3g                   │
│                              ✓ KSM-66 600mg             │
│                              ✓ Magnésium L-Threonate 400mg│
│                              ✓ L-Glutamine 5g           │
│                              ✓ 0 Proprietary Blend      │
│                                                         │
│                              À partir de 34,90€         │
│                                                         │
│                              [COMMANDER APEX REBUILD →] │
│                                                         │
└─────────────────────────────────────────────────────────┘

→ Layout 50/50 desktop, stack sur mobile
→ Image produit avec ombre/glow vert subtil
→ CTA bouton pleine largeur sur mobile
```

---

### SECTION 5 — LE PROTOCOLE 24H
**Objectif :** System selling — vendre le système, pas juste un produit.

```
┌─────────────────────────────────────────────────────────┐
│                                                         │
│          UN SYSTÈME. TROIS PHASES. 24H.                 │
│                                                         │
│  ●─────────────●─────────────●                         │
│  │             │             │                         │
│  PHASE 1       PHASE 2       PHASE 3                   │
│  INTRA         POST (45min)  NIGHT                     │
│                                                         │
│  APEX INTRA    APEX REBUILD  APEX NIGHT                 │
│  "Maintiens    "Reconstruit  "Amplifie la              │
│  l'énergie     tes fibres,   récupération              │
│  et réduit le  contrôle le   nocturne, maximise        │
│  catabolisme   cortisol"     la GH"                    │
│  en temps réel"                                         │
│                                                         │
│         [VOIR LE STACK COMPLET — 149€]                  │
│         ~~179€~~ — Économisez 30€                      │
│                                                         │
└─────────────────────────────────────────────────────────┘

→ Timeline visuelle (ligne horizontale avec dots)
→ Chaque phase = card expandable sur mobile
→ Badge "Économisez 30€" en APEX GOLD
```

---

### SECTION 6 — FORMULE TRANSPARENTE
**Objectif :** Construire la confiance. Différenciation vs concurrents.

```
┌─────────────────────────────────────────────────────────┐
│                                                         │
│     FORMULE TRANSPARENTE.                               │
│     DOSAGES CLINIQUES.                                  │
│     ÉTUDES PUBLIÉES.                                    │
│                                                         │
│  ┌───────────────────────────────────────────────────┐  │
│  │ INGRÉDIENT          │ DOSE    │ RÔLE              │  │
│  │─────────────────────┼─────────┼───────────────────│  │
│  │ HMB                 │ 3 000mg │ Anti-catabolisme  │  │
│  │ L-Glutamine         │ 5 000mg │ Glycogène + Immu. │  │
│  │ Magnésium L-Threon. │ 400mg   │ Récup. nerveuse   │  │
│  │ KSM-66 Ashwagandha  │ 600mg   │ -27% cortisol     │  │
│  │ L-Citrulline Malate │ 2 000mg │ -DOMS J+24/48     │  │
│  │ Électrolytes        │ 1 200mg │ Hydratation cell. │  │
│  └───────────────────────────────────────────────────┘  │
│                                                         │
│  [Voir toutes les études publiées →]                    │
│                                                         │
└─────────────────────────────────────────────────────────┘

→ Tableau interactif : clic sur ingrédient = tooltip avec résumé étude
→ Style "lab report" : police Space Grotesk, couleurs froides
→ Doses en APEX GREEN pour emphasize
```

---

### SECTION 7 — TESTIMONIALS
**Objectif :** Social proof riche. Lever les dernières objections.

```
→ Layout : Masonry grid desktop / Carousel mobile
→ Mix : Texte court + Photo utilisateur + Note
→ Filtres : "Musculation", "CrossFit", "Running", "Sports collectifs"
→ Vidéos UGC embed (TikTok ou mp4 court)
→ Trust badges : "Acheteur vérifié", "Badge Rebuilder 90 jours"
```

---

### SECTION 8 — GARANTIE + CTA FINAL

```
┌─────────────────────────────────────────────────────────┐
│                                                         │
│              GARANTIE REBUILDER 30 JOURS                │
│                                                         │
│  Si APEX REBUILD ne change pas ta récupération          │
│  en 30 jours, on te rembourse. Intégralement.           │
│  Sans retour. Sans question.                            │
│                                                         │
│         [COMMENCER LE PROTOCOLE APEX →]                 │
│                                                         │
│     Livraison 24-48H · Paiement sécurisé · 3x sans frais│
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## FOOTER

```
[Logo]          [Products]         [Company]       [Follow]
                APEX REBUILD       Notre Histoire  @apexrecover
                APEX NIGHT         Formules        TikTok
                APEX INTRA         Blog Science    Instagram
                Bundle Stack       Presse          YouTube
                                   Affiliés        
[Newsletter — "Protocoles + Science. Zéro spam."]
                                               © 2024 APEX RECOVER
```
