# Checkout Optimization — APEX RECOVER (Shopify)

## Principe Fondamental

Le checkout est la zone de conversion critique. Chaque élément supplémentaire = friction potentielle. Objectif : amener le client de "Cart" à "Confirmation" avec un maximum de fluidité et un minimum d'anxiété.

---

## Structure Checkout Recommandée

### Page Panier (Cart Page)
```
Layout :
Left column (65%) : Items list
Right column (35%) : Order summary + CTA

Éléments obligatoires :
✓ Photo produit + nom + saveur/format
✓ Quantité modifiable (+ / -)
✓ Sous-total
✓ Code promo input (discret, pas en évidence)
✓ "Livraison offerte à partir de 59€" progress bar
✓ Trust badges (sécurité, retour, livraison)
✓ Express checkout (Apple Pay, Google Pay, PayPal)

Upsell Cart (In-Cart Upsell) :
"Ajoute APEX NIGHT pour compléter ton protocole — +29,90€"
→ Bouton "Ajouter" one-click
→ S'affiche seulement si REBUILD dans le panier sans NIGHT
```

### Checkout Step 1 — Informations
```
Champs :
- Email (avec newsletter opt-in pre-coché — RGPD compliant)
- Prénom + Nom
- Adresse + Complément
- Code postal + Ville
- Pays (FR par défaut)
- Téléphone (requis pour la livraison)

Optimisations :
✓ Autofill activé (autocomplete attributes HTML)
✓ Validation temps réel (email format, code postal)
✓ Shop Pay proposé en top (pré-remplit tout)
✓ "Continuer en tant qu'invité" toujours disponible

Ne pas faire :
✗ Forcer la création de compte
✗ Demander la date de naissance
✗ Pop-ups ou distractions
```

### Checkout Step 2 — Livraison
```
Options :
1. Standard (3-5J) — Gratuite dès 59€, sinon 4,90€
2. Express (24-48H) — 7,90€ — "Livraison demain si commandé avant 15H"

Affichage :
→ Option Standard sélectionnée par défaut (psychologie ancrage)
→ Badge "Recommandé" sur Standard si panier > 59€
→ Date de livraison estimée pour chaque option
→ Pas de 3ème option pour éviter la paralysie du choix
```

### Checkout Step 3 — Paiement
```
Ordre des méthodes :
1. Apple Pay / Google Pay (si détecté)
2. Carte bancaire (CB, Visa, MC, Amex)
3. PayPal
4. 3x sans frais (Alma ou Scalapay)

Éléments de réassurance :
✓ Lock SSL icon + "Paiement 100% sécurisé"
✓ Logos CB/PayPal/Apple Pay visibles
✓ Rappel garantie 30 jours
✓ Récapitulatif commande visible (résumé sticky)

Champs carte :
→ Formatage automatique du numéro (4 4 4 4)
→ Détection automatique de la marque carte (Visa/MC logo)
→ CVV tooltip "Où trouver le CVV ?"
```

---

## Post-Purchase Flow

### Thank You Page
```
Structure :
1. Confirmation commande (#XXXXX)
2. Récapitulatif produits + adresse livraison
3. OTO (One-Time Offer) :
   "Avant de fermer — offre exclusive une seule fois :
   APEX NIGHT à 19,90€ au lieu de 29,90€ 
   Ajout à ta commande en cours — livraison groupée"
   → [OUI, J'AJOUTE] [Non merci]
4. "Et maintenant ?" : Protocole J1 à télécharger
5. Invite à la communauté Discord/IG
6. "Partage ton achat" → social share buttons

Email déclenché automatiquement :
→ Sujet : "C'est parti ! Ton APEX est en préparation."
→ Body : Récap + tracking link + protocole PDF joint
```

---

## Abandon Checkout Recovery

| Étape d'abandon | Canal | Délai | Message |
|-----------------|-------|-------|---------|
| Page panier | Email | H+1 | "Tu as oublié quelque chose." |
| Infos personnelles | Email | H+1 | "Ta commande attend." |
| Page paiement | Email | H+30min | "Un problème de paiement ?" |
| Tous | SMS | H+2 | "Ton APEX t'attend — livraison 24H" |
| Panier 7j | Email | J+7 | Dernier rappel + témoignage |

---

## Optimisations Techniques Shopify

```
□ Shopify Payments activé (frais réduits + Apple/Google Pay natif)
□ Alma ou Scalapay pour 3x sans frais (Shopify app)
□ Klaviyo Checkout Abandonment flow configuré
□ Postscript ou SMSbump pour SMS recovery (opt-in requis RGPD)
□ Shop Pay Installments (si marché US/UK)
□ Google Tag Manager avec Enhanced Ecommerce events
□ Meta Pixel : Purchase event + Conversion API (server-side)
□ Google Ads : Conversion tracking checkout completion
□ Klarna disponible (alternative buy-now-pay-later)
```

---

## Métriques Checkout Cibles

| Métrique | Baseline Marché | Cible APEX |
|----------|-----------------|------------|
| Cart to Checkout | 55-65% | 70% |
| Checkout Completion | 65-75% | 80% |
| Express Checkout Usage | 20-30% | 35% |
| OTO Acceptance (Thank You) | 10-15% | 18% |
| SMS Opt-in at Checkout | 25-35% | 40% |
