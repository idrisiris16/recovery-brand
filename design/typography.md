# Typography — APEX RECOVER

## Font Stack

### Headline — Bebas Neue (ou alternative : Anton)
```css
font-family: 'Bebas Neue', 'Anton', impact, sans-serif;
```
- Caractère : Puissance, impact, autorité
- Usage : H1, H2, grandes citations, chiffres clés
- Tracking recommandé : +0.02em à +0.05em
- Transformation : uppercase systématique
- Source Google Fonts : gratuit

### Body — Inter (ou alternative : DM Sans)
```css
font-family: 'Inter', 'DM Sans', system-ui, -apple-system, sans-serif;
```
- Caractère : Lisibilité maximale, modernité, technicité
- Usage : Body text, paragraphes, descriptions
- Raison : Excellente lisibilité sur écran, performance web, familier tech/science
- Source Google Fonts : gratuit

### Accent / Labels — Space Grotesk
```css
font-family: 'Space Grotesk', monospace;
```
- Caractère : Tech, précision, laboratoire
- Usage : Labels ingrédients, données chiffrées, badges, dosages
- Raison : Évoque la rigueur scientifique et la précision

---

## Échelle Typographique

### Desktop

```css
/* Display — Héros, grands statements */
--text-display: clamp(48px, 8vw, 96px);
font: 700 var(--text-display) 'Bebas Neue';
line-height: 0.95;
letter-spacing: 0.02em;

/* H1 — Titres de section principaux */
--text-h1: clamp(36px, 5vw, 64px);
font: 700 var(--text-h1) 'Bebas Neue';
line-height: 1.0;

/* H2 — Sous-sections */
--text-h2: clamp(28px, 3.5vw, 48px);
font: 700 var(--text-h2) 'Bebas Neue';
line-height: 1.1;

/* H3 — Cartes, features */
--text-h3: clamp(20px, 2.5vw, 28px);
font: 600 var(--text-h3) 'Inter';
line-height: 1.3;

/* Body Large — Lead paragraphs */
--text-body-lg: clamp(16px, 1.5vw, 20px);
font: 400 var(--text-body-lg) 'Inter';
line-height: 1.65;

/* Body — Standard */
--text-body: 16px;
font: 400 var(--text-body) 'Inter';
line-height: 1.7;

/* Small — Labels, meta */
--text-sm: 14px;
font: 400 var(--text-sm) 'Space Grotesk';
line-height: 1.5;

/* XSmall — Legal, footnotes */
--text-xs: 12px;
font: 400 var(--text-xs) 'Inter';
line-height: 1.5;
```

### Mobile Adjustments
```css
/* Sur mobile : Display réduit mais toujours impactant */
@media (max-width: 768px) {
  --text-display: clamp(40px, 10vw, 60px);
  --text-h1: clamp(32px, 8vw, 44px);
  --text-h2: clamp(24px, 6vw, 36px);
  --text-body: 15px;  /* légèrement réduit */
}
```

---

## Styles de Texte Spéciaux

### Stat Display (Chiffres clés)
```css
.stat-number {
  font-family: 'Bebas Neue', sans-serif;
  font-size: clamp(56px, 10vw, 120px);
  color: #00FF85;  /* APEX GREEN */
  line-height: 1.0;
}
.stat-label {
  font-family: 'Space Grotesk', monospace;
  font-size: 14px;
  color: #8E8E93;
  text-transform: uppercase;
  letter-spacing: 0.1em;
}
```

### Ingredient Label (Tableau dosages)
```css
.ingredient-name {
  font-family: 'Space Grotesk', monospace;
  font-size: 13px;
  color: #F5F5F0;
  text-transform: uppercase;
  letter-spacing: 0.08em;
}
.ingredient-dose {
  font-family: 'Bebas Neue', sans-serif;
  font-size: 20px;
  color: #00FF85;
}
```

### Quote / Testimonial
```css
.quote {
  font-family: 'Inter', sans-serif;
  font-size: 18px;
  font-style: italic;
  font-weight: 300;
  color: #E0E0E0;
  line-height: 1.7;
}
```

### Badge / Label
```css
.badge {
  font-family: 'Space Grotesk', monospace;
  font-size: 11px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.12em;
}
```

---

## Règles Typographiques

### Do's
- ✓ Uppercase systématique pour Bebas Neue
- ✓ Line-height généreux sur body (1.6-1.7) pour lisibilité
- ✓ Contraste minimum 4.5:1 pour tout texte lisible
- ✓ Max 65-70 caractères par ligne sur desktop
- ✓ Max 45-50 caractères par ligne sur mobile

### Don'ts
- ❌ Jamais Inter en display / très grands titres (trop neutre)
- ❌ Jamais Bebas Neue en body text (illisible en petit)
- ❌ Jamais d'italique sur Bebas Neue (pas de variant)
- ❌ Pas de plus de 3 familles de polices sur une page
- ❌ Éviter font-weight < 400 sur fond sombre (illisible)
- ❌ Pas de line-height < 1.4 sur body text

---

## Chargement Performance

```html
<!-- Google Fonts optimisé -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Inter:wght@300;400;500;600&family=Space+Grotesk:wght@400;500;600&display=swap" rel="stylesheet">
```

**Alternative self-hosted (performance maximale) :**
- Convertir en WOFF2
- Précharger les fonts critiques avec `<link rel="preload">`
- Subset uniquement les caractères latins + accent français
