# UI Direction — APEX RECOVER

## Concept Design Global

**Nom interne :** "Dark Performance Lab"

L'interface doit évoquer un laboratoire de performance de haute technologie — pas une salle de sport, pas une pharmacie. La sensation visuelle : entrer dans les coulisses du staff technique d'une équipe olympique.

---

## Références Visuelles

| Référence | Ce qu'on emprunte |
|-----------|------------------|
| Jolt.fr | Structure hero épurée, contraste fort |
| Momentous.com | Rigueur scientifique, whitespace premium |
| Whoop.com | Dark UI, data-driven aesthetics |
| Nike Lab | Minimalisme, typographie bold |
| Rapha (cyclisme) | Storytelling produit long-form, premium photography |
| Bryan Johnson Blueprint | Codes biohacking, transparence clinique |

---

## Direction Artistique

### Photographie
- **Style dominant** : High-contrast studio + action sport
- **Couleurs photo** : Désaturées avec accent unique (vert néon ou blanc)
- **Sujets** : Athlètes réels (pas de models plastifiés) — sueur, effort, concentration
- **Interdits** : Sourires forcés, poses artificielles, stock photos
- **Textures** : Béton brut, métal brossé, eau en mouvement

### Illustrations / Graphiques
- Infographies anatomiques minimalistes (muscles, molécules, graphes)
- Diagrammes de protocoles (style schéma technique, pas cartoon)
- Icônes : trait fin, style "wireframe"

### Vidéo
- Slow motion (120-240fps) des mouvements sportifs
- Macro : dissolution de poudre dans l'eau, texture produit
- Color grading : bleu-vert froid ou monochrome avec accent

---

## Identité Visuelle Produit

### Packaging Concept
- Fond noir mat (effet "haut de gamme laboratory")
- Police bold blanche (lisibilité maximale)
- Un seul accent couleur par ligne produit
- Tableau dosages visible sur face avant (différenciateur vs concurrents)
- Matériaux : aluminium brossé pour les pots premium, doypack recyclable pour formats voyage

### Hiérarchie Produit par Couleur
- APEX REBUILD (Post) → Accent Vert Électrique #00FF85
- APEX NIGHT (Nuit) → Accent Violet Profond #7B2FBE
- APEX INTRA (Pendant) → Accent Bleu Électrique #0066FF
- APEX STACK (Bundle) → Or/Cuivre #C9903A

---

## Principes UI Shopify

### Mobile First (70%+ du trafic)
- CTA toujours visible en sticky sur mobile
- Images produit zoomables et swipeables
- Checkout optimisé pour 1 main / pouce
- Temps de chargement < 2.5s (LCP)

### Desktop Enhancement
- Sections parallax légères pour depth
- Hover states riches sur produits
- Animations subtiles au scroll (pas d'autoplay vidéo sans mute)

### Densité d'Information
- Sections "aérées" mais pas vides
- Chaque section a un objectif conversion précis
- Pas de décoratif sans fonction

---

## Architecture de la Page (Ordre des Blocs)

### Homepage
1. Nav sticky (logo + 3 liens + CTA)
2. Hero plein écran avec vidéo/image + headline
3. Social proof bar (chiffres clés)
4. Le Problème (section éducation)
5. La Solution (présentation produit héros)
6. Le Protocole 24H (system selling)
7. Formule Transparente
8. Testimonials (carousel mobile-optimized)
9. Bundle/Offre + Garantie
10. FAQ
11. Footer

### PDP (Product Detail Page)
1. Images produit (6 minimum : différents angles + lifestyle + formule)
2. Nom + Headline punch
3. Prix + Variant selector + Add to cart (sticky sur mobile)
4. Promesse centrale (3 bullets)
5. Formule transparente avec tableau
6. Protocole d'utilisation
7. Social proof (UGC photos + avis)
8. Études et sources (expandable)
9. Comparatif vs concurrents
10. Bundle upsell
11. FAQ produit
12. Related products
