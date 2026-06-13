# Meta Ads Framework — APEX RECOVER

## Structure de Compte Meta

```
COMPTE PUBLICITAIRE APEX
│
├── CAMPAGNE 1 — ACQUISITION (Advantage+ Shopping)
│   ├── Budget : 60-70% du budget Meta
│   ├── Objectif : Sales (pixel optimisé)
│   └── Créatifs : UGC + Product + Education (mix 40/30/30)
│
├── CAMPAGNE 2 — RETARGETING
│   ├── Budget : 20-25% du budget Meta
│   ├── Audiences : Visitors 30j + Cart 7j + Viewers 50% 14j
│   └── Créatifs : Testimonial + Offre + Urgence
│
└── CAMPAGNE 3 — RETENTION / LOOKALIKE
    ├── Budget : 10-15% du budget Meta
    ├── Audiences : LAL 1% acheteurs + LAL 1% email list
    └── Créatifs : Protocole système + Bundle
```

---

## Créatifs par Niveau de Funnel

### TOFU — Cold Traffic
**Format :** Vidéo 15-30s ou Carousel
**Message :** Problème/Révélation
**Headline :** "Tu t'entraînes dur. Et après ?"
**Primary Text :**
```
72% des sportifs récupèrent à 60% de leur capacité.
Sans le savoir.

Le cortisol post-effort. Le catabolisme musculaire. L'épuisement neural.
3 mécanismes qui sabotent tes gains chaque jour.

APEX REBUILD les adresse tous les trois.
Dosages cliniques. Transparence totale.

→ Satisfait ou remboursé 30 jours.
```

### MOFU — Consideration
**Format :** Carousel (formule) ou Testimonial vidéo
**Message :** Preuve sociale + Différenciation
**Headline :** "Formule transparente. Dosages cliniques."

### BOFU — Conversion (Retargeting)
**Format :** Single image/vidéo courte
**Message :** Urgence + Garantie + Offre
**Headline :** "30 jours ou remboursé. Sans question."

---

## Tests Créatifs Prioritaires

| Variable | A | B | KPI |
|----------|---|---|-----|
| Hook | Problème | Chiffre | CTR |
| Format | Vidéo UGC | Image produit | CPA |
| CTA | "Découvrir" | "Commander" | CVR |
| Headline | Bénéfice | Preuve sociale | CTR |
| Offre | -10% first order | Livraison offerte | CVR |

---

## KPIs Meta Cibles

| Métrique | Cible Phase 1 | Cible Phase 2 |
|----------|---------------|---------------|
| CPM | < 12€ | < 10€ |
| CTR | > 1,5% | > 2% |
| CPC | < 0,80€ | < 0,60€ |
| Landing CVR | > 3% | > 4% |
| CPA | < 40€ | < 30€ |
| ROAS | > 2,5x | > 3,5x |

---

## Advantage+ Shopping Configuration

- Budget : CBO (campaign budget) — pas d'ABO en phase initiale
- Pixel events : ViewContent → AddToCart → InitiateCheckout → Purchase
- Attribution : 7-day click, 1-day view
- Créatifs : 6-10 assets par campagne (Meta optimise automatiquement)
- Refresh : Nouveaux créatifs dès que frequency > 3.0 sur 7 jours

---

## Retargeting Audiences + Messages

| Audience | Fenêtre | Message |
|----------|---------|---------|
| Product page visitors | 30j | Testimonial + formule |
| Add to cart | 7j | Urgence stock + garantie |
| Initiate checkout | 3j | Offre flash 24H |
| Customers (reachat) | 60j | Nouveau produit / bundle |
| Email list | Rolling | Abonnement -15% |
