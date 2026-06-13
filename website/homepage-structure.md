# Homepage Structure — APEX RECOVER (Shopify)

## Sections Shopify — Ordre & Specs

### SECTION 0 — Announcement Bar (sticky top)
```
Type : Shopify native announcement bar
Contenu : "🚀 Livraison offerte dès 59€ — Récupère en 24H ou remboursé"
Animation : Défilement si plusieurs messages
Couleur : #00FF85 fond / #0A0A0A texte
```

### SECTION 1 — Header / Navigation
```
Type : Sticky header, scroll-triggered background
Logo : Left aligned
Nav links : Products | Le Protocole | Science | Avis
CTA : "Commander" — bouton APEX GREEN
Panier : Icon + counter
Mobile : Hamburger full-screen overlay
```

### SECTION 2 — Hero
```
Type : Custom section — Video Background
Vidéo : hero.mp4 (autoplay, muted, loop) — 9:16 mobile / 16:9 desktop
Overlay : gradient bottom 60%
Content :
  - Headline (Bebas Neue, display size)
  - Sous-headline (Inter, body large)
  - 2 CTAs : Primary (APEX GREEN) + Secondary (outline white)
  - Trust strip : ★ rating + nombre Rebuilders + certifications
Height : 100vh desktop, 90vh mobile
```

### SECTION 3 — Social Proof Bar
```
Type : Marquee ou grid 5 colonnes
Items : Rating | Nombre clients | Made in France | 0 Prop Blend | Garantie
Fond : #1C1C1E
Animation : Count-up au scroll (IntersectionObserver)
```

### SECTION 4 — Le Problème (Pain Section)
```
Type : Section 3 colonnes
Layout : Titre centré + 3 cards problème
Cards : Icône + Titre + Description courte + Stat chiffrée
Fond : #0A0A0A avec bordures subtiles sur cards
CTA bas : "Découvrir la Solution →"
```

### SECTION 5 — Produit Héros
```
Type : Product feature section (image + contenu)
Layout : 50/50 — Image left, copy right (inverse mobile)
Image : Product hero shot + background minimal
Content : Nom produit | Headline | 5 benefits bullets | Prix | CTA
Rating inline : ★★★★★ X avis
CTA : Bouton primaire + link "Voir la formule complète"
```

### SECTION 6 — Protocole 24H (System Selling)
```
Type : Custom timeline section
Layout : Timeline horizontale desktop / verticale mobile
3 étapes : INTRA | POST | NIGHT
Chaque étape : Icône phase + Produit + Bénéfice court
Bottom : CTA bundle "Voir le Stack Complet"
Fond : Gradient #0A0A0A → #0D1A0F
```

### SECTION 7 — Formule Transparente
```
Type : Table/accordion section
Headline centré
Tableau : Ingrédient | Dose | Rôle (expandable sur mobile)
Accent : Doses en APEX GREEN
Toggle : "Voir les études →" expand
Font : Space Grotesk pour tableau
```

### SECTION 8 — Testimonials
```
Type : Reviews carousel + UGC grid
Desktop : Masonry 3 colonnes
Mobile : Carousel swipeable
Contenu : Texte + Nom + Sport + Rating + Photo optionnelle
Filter tags : CrossFit | Musculation | Running | Cyclisme
Source : Intégration Judge.me ou Okendo
```

### SECTION 9 — Stats Block
```
Type : Stats grande taille
Layout : 4 chiffres + labels
Contenu :
  2 847+ Rebuilders actifs
  94% voient la différence en 14J
  4.9★ sur 1800+ avis
  1.2% taux de retour
Chiffres : Bebas Neue / APEX GREEN
```

### SECTION 10 — Garantie + CTA Final
```
Type : Full-width section + CTA
Fond : #1C1C1E avec bordure top APEX GREEN
Icon : Shield ou badge
Copy : Garantie 30 jours + CTA "Commencer le Protocole"
Sub-copy : Trust badges inline
```

### SECTION 11 — FAQ (Accordéon)
```
Type : Accordion FAQ (Shopify native ou custom)
8-10 questions prioritaires
Contenu : Voir homepage-copy.md
Schema markup FAQ (SEO boost)
```

### SECTION 12 — Footer
```
Colonnes : Logo+tagline | Produits | Entreprise | Légal | Réseaux
Newsletter : Email opt-in → Klaviyo
Certifications : Logos bas de footer
```

---

## Performance Checklist Shopify

```
□ Thème : sections dynamiques — pas de code en dur
□ Metafields pour données produit dynamiques
□ Klaviyo embedded form (pas popup bloquant)
□ Judge.me ou Okendo reviews widget
□ Sticky ATC mobile (app Shopify ou snippet custom)
□ PageSpeed Insights score > 80 mobile
□ OG tags configurés (partage social)
□ Hreflang si multi-langue (FR/EN/BE)
□ Sitemap XML soumis Google Search Console
□ Analytics GA4 + Meta Pixel configurés
```
