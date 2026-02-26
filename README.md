# FOLYO — Portfolio Builder

Créez un site portfolio complet **sans coder**. Un seul fichier HTML, zéro dépendance serveur.

## Fonctionnalités

- **37 thèmes** + nuances (teinte, saturation, luminosité)
- **6 templates typographiques** (Pro, Artistique, Cyber, Roman, Brut, Zen…)
- **15 effets de fond** animés (particules, grain, grille, ondes…)
- **Collections** d'images avec covers, grilles ajustables, lightbox
- **Gestionnaire de pages dynamique** — créez autant de pages que vous voulez :
  - 🎨 Portfolio (collections d'images)
  - 🛒 Boutique (produits + Stripe Payment Links)
  - 🚀 Landing Page (hero + CTA)
  - 📝 Page libre (blocs texte/image)
- **Export ZIP** complet : toutes les pages + nav câblée + README + deploy.sh
- **SEO** : titre, description, Open Graph
- **Formulaire de contact** : mailto, Formspree ou Web3Forms
- **Undo/Redo** (30 états), auto-save, backup JSON

## Quick Start

1. Ouvrez `index.html` dans votre navigateur
2. Personnalisez tout : textes, thème, images, layout
3. Ajoutez des pages via ⚙ → "Pages du site" → "+ Nouvelle page"
4. Cliquez **📦 Exporter ZIP**
5. Déployez le ZIP sur GitHub Pages, Netlify, ou n'importe quel hébergeur

## Déploiement GitHub Pages

```bash
unzip mon-site.zip -d mon-site && cd mon-site
bash deploy.sh
# Puis : Settings → Pages → Source: main
```

## Tech

- HTML/CSS/JS pur — aucun framework, aucun build
- ~370KB tout inclus
- Fonctionne 100% offline
- JSZip (CDN) pour la génération du ZIP

## Licence

MIT
