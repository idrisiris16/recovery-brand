# Conversion UX Principles — APEX RECOVER

## Les 7 Commandements UX Conversion

### 1. Friction Zéro vers l'Achat
Chaque clic supplémentaire vers le panier coûte ~15% de conversion.
- CTA "Ajouter au panier" visible SANS scroll sur desktop ET mobile
- Sticky Add-to-Cart sur mobile dès le premier scroll
- Variant selection (saveur/format) inline — pas de page séparée
- "Quick add" depuis les pages collection

### 2. Trust à Chaque Étape
L'anxiété d'achat en ligne = taux d'abandon. La supprimer = conversion.
- Badges de réassurance sous CHAQUE CTA (livraison, retour, paiement)
- Afficher le nombre de reviews au minimum 2 fois par page PDP
- Montrer les logos de paiement (CB, PayPal, Apple Pay) au moment de l'hésitation
- Garantie visible sans scroll

### 3. Mobile Obsession
70%+ du trafic = mobile. Design mobile first. Ne pas "adapter" le desktop.
- Tous les boutons min 48px de hauteur (pointer target)
- Police body min 15px
- Images optimisées WebP < 100KB par image visible
- Checkout natif Shopify : ne pas le sur-customiser
- Temps de chargement : LCP < 2.5s, FID < 100ms, CLS < 0.1

### 4. L'Urgence Sans Manipulation
L'urgence fonctionne. La fausse urgence détruit la confiance.
- Compteur stock réel ("47 unités restantes") — seulement si vrai
- "Livraison aujourd'hui si commandé avant 15H" — seulement si opérationnel
- Pas de faux timers qui se reset. Jamais.
- L'urgence réelle : nouvelles saveurs, éditions limitées, offre intro

### 5. La Preuve Sociale Stratégique
Placer la preuve sociale juste AVANT le point de friction.
- Review count juste avant le prix
- Témoignages juste avant le CTA final
- Nombre d'acheteurs actifs juste avant la section garantie
- UGC vidéo sur la PDP = +35% conversion moyenne

### 6. Personnalisation Légère
Sans complexité, créer la sensation d'expérience personnalisée.
- Quiz "Quel protocole pour ton sport ?" → Recommandation produit
- "Les Rebuilders qui font du CrossFit choisissent souvent..."
- Recommendations post-achat basées sur le sport mentionné

### 7. L'Exit Intent Intelligent
Récupérer 15-20% des abandons sans être agressif.
- Exit popup unique — apparaît UNE seule fois par session
- Contenu : Offre de valeur (ex: -10% + étude gratuite) plutôt que simple remise
- Sur mobile : slide-up après 30s d'inactivité, pas d'exit intent (no cursor)

---

## Checkout Optimization (Shopify)

### 3-Step Checkout
```
Étape 1 : Informations (email + adresse)
  → Pre-fill avec Shop Pay si disponible
  → Validation en temps réel (email format, code postal)
  → Ordre : Email → Prénom/Nom → Adresse → Code postal → Ville

Étape 2 : Livraison
  → Option Standard toujours en premier (psychologie : ancrage)
  → Option Express avec badge "Livraison demain si commandé avant 15H"
  → Pas plus de 2 options pour éviter la paralysie du choix

Étape 3 : Paiement
  → Apple Pay / Google Pay EN PREMIER (conversion +25%)
  → CB Standard ensuite
  → PayPal en troisième position
  → 3x sans frais (Alma/Scalapay) comme option visible
  → Trust badges : SSL, certifications
```

### Abandon Checkout Recovery
- Email H+1 : "Tu as oublié quelque chose" + récap panier
- Email H+24 : Témoignage fort + garantie rappelée
- SMS H+2 (si opt-in) : "Ton APEX t'attend — livraison garantie sous 48H"

---

## A/B Tests Prioritaires (Par ordre ROI estimé)

| Test | Variant A | Variant B | KPI |
|------|-----------|-----------|-----|
| CTA Color | APEX GREEN | Orange #FF6B00 | CTR + CVR |
| Hero Headline | Problème/Solution | Chiffre/Impact | Bounce rate |
| Price Display | 54,90€ | 54€90 | CVR PDP |
| Guarantee Position | Sous CTA | Section dédiée bas | CVR |
| Social Proof | Rating + Nombre | Testimonial court | Trust |
| Bundle Offer | -20% affiché | "Économisez 30€" | AOV |
| Mobile CTA Text | "Ajouter au panier" | "Commander maintenant" | Mobile CVR |

---

## Vitesse de Page — Checklist Shopify

```
Performance (Core Web Vitals)
□ LCP < 2.5s — Image hero compressée + préchargée
□ FID < 100ms — Minimal JavaScript synchrone
□ CLS < 0.1 — Dimensions images définies, fonts préchargées

Images
□ WebP format pour toutes les images
□ Lazy loading sauf hero
□ Responsive srcset (400px, 800px, 1200px)
□ Compression : TinyPNG ou Squoosh avant upload

Scripts
□ Google Analytics via GTM (non-blocking)
□ Klaviyo script asynchrone
□ Pas de scripts tiers non essentiels
□ Criteo/Meta Pixel : event-driven, non-blocking

Thème Shopify
□ Unused CSS purged
□ Fonts subset (Latin + latin-ext uniquement)
□ Pas de font-weight inutilisés préchargés
□ Shopify CDN pour tous les assets
```

---

## Heatmap & Session Recording Plan

### Outils recommandés
- **Microsoft Clarity** (gratuit) — session recordings + heatmaps
- **Hotjar** (payant) — funnel analysis + conversion tracking

### Ce qu'on mesure
1. Jusqu'où les users scrollent sur homepage (< 50% scroll = hero fail)
2. Clics sur les éléments non-cliquables (signal d'expectation frustrée)
3. Rage clicks (bug ou friction UX)
4. Abandon point sur PDP (où l'hésitation commence)
5. Temps passé sur la section formule vs testimonials

### Triggers d'alerte
- Scroll depth homepage < 40% → retravailler hero
- Click-through CTA hero < 3% → tester headline ou CTA
- PDP to Cart < 8% → friction sur prix ou formule
- Cart to Checkout < 70% → urgence ou réassurance insuffisante
- Checkout Completion < 80% → friction checkout
