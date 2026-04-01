# Trans Poitou — Redesign One-Page

## Description
Maquette one-page premium redesignant le site vitrine de Trans Poitou, entreprise familiale de transport de marchandises industrielles (France & Espagne).

## Stack technique
- HTML / CSS / JS inline (fichier unique `index.html`)
- Google Fonts : Outfit (headings) + Figtree (body)
- Zéro framework, zéro dépendance

## Fichiers principaux
- `index.html` — Maquette complète one-page

## Décisions architecturales
- Style "Industrial Clean" : grille asymétrique, typo impactante, palette rouge accent #C41A1A + charcoal + off-white
- Logo SVG inline avec variantes clair/sombre (camion stylisé + texte)
- Bento grid pour les services (cards de tailles différentes)
- Carrousel galerie infini en CSS pur (keyframes + items dupliqués)
- Marquee band rouge avec destinations Espagne
- Section route avec liste typographique des villes (pas de carte)
- IntersectionObserver avec 3 types d'animations (fade-up, scale, slide)
- Mobile-first, responsive 768px / 1024px

## Contenu
- Textes réels extraits du site trans-poitou.com
- 4 images réelles du site + 2 fallbacks picsum
- Contact : 05 49 54 62 29, trans-poitou@wanadoo.fr
