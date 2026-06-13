# Product Page Structure — APEX RECOVER (Shopify PDP)

## Objectif PDP

Convertir un visiteur "intéressé" en acheteur convaincu.
Chaque bloc doit éliminer une objection spécifique.

---

## Layout PDP — Structure Complète

### BLOC 1 — Breadcrumb + Image Gallery
```
Accueil > Produits > APEX REBUILD

Images (6 minimum) :
1. Hero shot produit sur fond noir
2. Pot ouvert, texture poudre visible
3. Tableau ingrédients zoom
4. Lifestyle : athlète avec shaker post-workout
5. Infographie "Protocole 45min" 
6. Comparaison dosages vs marché

Desktop : Main image + thumbnails verticales (left)
Mobile : Swipeable carousel fullwidth, dots navigation
Zoom : Pinch-to-zoom mobile, hover zoom desktop
```

### BLOC 2 — Informations Produit (Above the fold)
```
APEX REBUILD
Post-Workout Récupération Avancée
★★★★★ 4.9 (1 247 avis vérifiés) — Voir les avis ↓

Saveur :
[Citron-Gingembre ●] [Fruits Rouges] [Neutre]

Format :
[20 doses — 34,90€] [40 doses — 54,90€ ●] [Abonnement — 46,67€/mois]

Prix/dose affiché dynamiquement : "1,37€ / dose"

[AJOUTER AU PANIER ——————————]  ← full width, APEX GREEN
[PayPal] [Apple Pay] [Google Pay]  ← express checkout

✓ Livraison 24-48H gratuite dès 59€
✓ Retour 30 jours sans question  
✓ Paiement 3x sans frais disponible
```

### BLOC 3 — Promesse Courte (3 bullets)
```
→ Réduit les DOMS (courbatures) de 48-72H à 24H
→ Contrôle le cortisol post-effort (-27% avec KSM-66)
→ Reconstruit les fibres musculaires dans la fenêtre critique 45min
```

### BLOC 4 — Description / Storytelling
```
Format : 2-3 paragraphes courts
Contenu :
- Le problème (fenêtre catabolique)
- La solution (protocole 24H, formule ciblée)
- La différence APEX (transparence, dosages cliniques)
(Voir product-page-copy.md pour copy détaillée)
```

### BLOC 5 — Formule Complète (Tableau)
```
Composant : Table interactif avec tooltips
Colonnes : Ingrédient | Dose | Bénéfice | Étude
Interaction desktop : Hover = tooltip résumé étude
Interaction mobile : Tap = modal avec détail
CTA bas : "Voir toutes les études publiées →" (page dédiée ou modal PDF)
```

### BLOC 6 — Mode d'Emploi
```
Format : Steps visuels (1-2-3)
Quand → Comment → Conseils Pro
Visuel : Icônes simples + texte concis
```

### BLOC 7 — Bundle / Upsell
```
"Complète ton Protocole 24H"
Card APEX NIGHT : Image + Prix + "Ajouter au bundle"
Économie affichée : "Économisez 20€ ensemble"
CTA : "Voir le Bundle" ou "Ajouter APEX NIGHT"
```

### BLOC 8 — Avis Clients
```
Summary : Score global + distribution étoiles (barre graphique)
Filtre : Tri par sport / Tri par note
Pagination : Load more (pas infinite scroll)
Photos : UGC photos incluses dans avis si soumises
Badge : "Acheteur vérifié" sur chaque avis
Source : Judge.me ou Okendo widget
```

### BLOC 9 — FAQ Produit (Accordéon)
```
8 questions spécifiques au produit
(Voir product-page-copy.md section FAQ)
Schema FAQ markup pour SEO
```

### BLOC 10 — Produits Associés
```
"Les Rebuilders achètent aussi..."
3-4 produits — APEX NIGHT, Shaker, Bundle
Layout : Grid horizontal scroll mobile
```

---

## Sticky ATC (Mobile Critical)

```
Position : Bottom fixed, z-index élevé
Contenu : Nom produit + Prix + [AJOUTER AU PANIER]
Apparition : Dès que le CTA principal sort du viewport
Disparition : Quand page checkout active
```

---

## Trust Signals Placement Map

| Trust Signal | Emplacement |
|-------------|------------|
| Rating ★★★★★ | Header produit (avant prix) |
| "Acheteur vérifié" | Chaque review |
| Garantie 30j | Sous CTA principal |
| Fabriqué FR | Sous CTA + Footer PDP |
| Informed Sport | Bloc formule |
| SSL / Paiement sécurisé | Checkout sticky |

---

## SEO PDP

```
Title tag : "APEX REBUILD — Post-Workout Récupération | Dosages Cliniques"
Meta description : "Post-workout scientifiquement formulé — HMB 3g, KSM-66 600mg. 
Récupère en 24H. 0 proprietary blend. Satisfait ou remboursé 30 jours. ★★★★★"
H1 : "APEX REBUILD — Post-Workout Récupération Avancée"
Alt texts : Descriptifs + mots-clés naturels
Schema : Product + Review + FAQ markup
```
