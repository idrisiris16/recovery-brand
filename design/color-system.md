# Color System — APEX RECOVER

## Palette Principale

### Core Colors

```
APEX BLACK       #0A0A0A    rgb(10, 10, 10)
→ Background principal, fonds de section, packaging

APEX WHITE       #F5F5F0    rgb(245, 245, 240)
→ Texte principal sur fond sombre, backgrounds secondaires

APEX GRAY        #1C1C1E    rgb(28, 28, 30)
→ Cards, sections alternatives, surface élevée

APEX GRAY LIGHT  #2C2C2E    rgb(44, 44, 46)
→ Borders, dividers, inputs background

APEX MUTED       #8E8E93    rgb(142, 142, 147)
→ Texte secondaire, labels, sous-titres
```

### Accent Colors (par ligne produit)

```
APEX GREEN       #00FF85    rgb(0, 255, 133)    — REBUILD (Post-workout)
→ CTAs principaux, highlights, badges "bestseller"
→ Utiliser avec parcimonie : maximum 5% de la surface totale

APEX VIOLET      #7B2FBE    rgb(123, 47, 190)   — NIGHT (Nocturne)
→ Sections nuit, gradient de profondeur

APEX BLUE        #0066FF    rgb(0, 102, 255)    — INTRA (Pendant effort)
→ Accent secondaire, liens actifs

APEX GOLD        #C9903A    rgb(201, 144, 58)   — STACK (Bundle premium)
→ Badges "offre exclusive", éléments premium
```

---

## Système de Couleurs Fonctionnelles

```
SUCCESS          #00C853    — Confirmations, checkmarks
WARNING          #FF6B00    — Urgences, stock limité
ERROR            #FF3B30    — Erreurs, alertes
INFO             #0066FF    — Information, tooltips

TRUST BADGE BG   #1C1C1E    — Fond badges de réassurance
TRUST BADGE TEXT #F5F5F0    — Texte badges
```

---

## Gradients

```css
/* Hero Gradient — direction performance */
--gradient-hero: linear-gradient(
  135deg, 
  #0A0A0A 0%, 
  #1C1C1E 50%, 
  #0D1A0F 100%
);

/* Green Accent Glow */
--gradient-accent: radial-gradient(
  circle at center,
  rgba(0, 255, 133, 0.15) 0%,
  transparent 70%
);

/* Product Card Hover */
--gradient-card: linear-gradient(
  180deg,
  #1C1C1E 0%,
  #0A0A0A 100%
);

/* Night Product Gradient */
--gradient-night: linear-gradient(
  135deg,
  #0A0A0A 0%,
  #1A0A2E 100%
);

/* CTA Button */
--gradient-cta: linear-gradient(
  90deg,
  #00FF85 0%,
  #00CC6A 100%
);
```

---

## Règles d'Usage

### CTA Principal (Add to Cart / Commander)
- Fond : APEX GREEN #00FF85
- Texte : APEX BLACK #0A0A0A
- Hover : légèrement plus foncé + micro-shadow
- Jamais de CTA en blanc ou gris — doit sortir visuellement

### CTA Secondaire (Voir plus / Explorer)
- Fond : transparent
- Bordure : 1px APEX WHITE
- Texte : APEX WHITE
- Hover : fond blanc 10% opacité

### Texte sur fond sombre
- Heading : #F5F5F0
- Body : #E0E0E0 (légèrement atténué pour lisibilité longue durée)
- Muted : #8E8E93

### Sections Alternées
- Section principale : #0A0A0A
- Section alternative : #1C1C1E
- Section highlight (produit) : #1C1C1E + border-top 1px #00FF85

---

## Accessibilité (WCAG AA)

```
APEX GREEN sur APEX BLACK    → Ratio 12.4:1  ✓ AAA
APEX WHITE sur APEX BLACK    → Ratio 19.2:1  ✓ AAA
APEX MUTED sur APEX BLACK    → Ratio 4.8:1   ✓ AA
APEX GRAY LIGHT sur BLACK    → Usage décoratif uniquement (non-text)
```

---

## Application Mobile

- Fonds toujours #0A0A0A (économie batterie OLED)
- Accent vert uniquement sur éléments interactifs
- Pas de blanc pur (#FFFFFF) — trop agressif sur OLED
- Dark mode natif par défaut

---

## Don'ts Couleurs

- ❌ Pas de fond blanc pour des sections entières
- ❌ Pas de vert sur violet (clash de produits)
- ❌ Pas plus de 2 accents sur une même page
- ❌ Pas de texte muted (#8E8E93) sur fond card (#1C1C1E) — ratio insuffisant
- ❌ Pas de gradient arc-en-ciel ou multicolore
