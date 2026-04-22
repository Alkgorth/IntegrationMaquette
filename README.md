# Intégration Maquette Figma - Landing Page

## 📋 Description
Intégration d'une maquette Figma en HTML/CSS pour une landing page vitrine.

## 🛠️ Technologies utilisées
- HTML5
- CSS3
- SASS (compilation via Live Sass Compiler)

## 📁 Structure du projet

```
IntegrationMaquette/
├── index.html                 # Page principale
├── .gitignore                 # Fichiers à ignorer pour Git
├── README.md                  # Cette documentation
├── assets/                    # Fichiers médias et ressources
│   ├── images/               # Images du projet
│   ├── fonts/                # Fonts personnalisées
│   └── icons/                # Icônes (SVG, PNG, etc.)
├── css/                       # CSS compilé (généré)
│   └── style.css             # Fichier CSS généré par SASS
└── scss/                      # Fichiers SASS source
    ├── style.scss            # Fichier principal SASS
    ├── base/                 # Styles de base
    │   ├── _reset.scss       # Reset/Normalize
    │   └── _typography.scss  # Typographie
    ├── layout/               # Mises en page
    │   ├── _header.scss
    │   ├── _footer.scss
    │   └── _main.scss
    ├── components/           # Composants réutilisables
    │   └── [composants.scss]
    └── utils/                # Variables, mixins, functions
        ├── _variables.scss
        ├── _mixins.scss
        └── _functions.scss
```

## 🚀 Installation & Utilisation

### Prérequis
- VS Code avec l'extension **Live Sass Compiler** installée

### Compilation SASS
1. Installer l'extension **Live Sass Compiler** via le marketplace VS Code
2. Ouvrir le projet dans VS Code
3. Cliquer sur "Watch Sass" en bas à droite
4. Les fichiers SCSS seront automatiquement compilés en CSS

### Serveur local (optionnel)
Utiliser l'extension **Live Server** pour voir les modifications en temps réel dans le navigateur.

## 📝 Guide de développement

### Ajouter une font personnalisée
1. Placer les fichiers de police dans `assets/fonts/`
2. Les déclarer dans `scss/base/_typography.scss`

### Ajouter des images
1. Placer les images dans `assets/images/`
2. Les référencer en HTML ou CSS avec le chemin `assets/images/...`

### Ajouter des icônes
1. Placer les icônes SVG dans `assets/icons/`
2. Les intégrer directement en HTML ou via CSS

## 🎨 Variables SASS
Éditer `scss/utils/_variables.scss` pour centraliser :
- Couleurs
- Typographies
- Espacements
- Points de rupture (breakpoints)

## 📦 Git
Le projet est prêt pour Git :
```bash
git init
git add .
git commit -m "Initial commit: Landing page setup"
git branch -M main
git remote add origin [URL_REPO]
git push -u origin main
```

Le fichier `.gitignore` est configuré pour exclure les fichiers générés et temporaires.

## ✅ Checklist d'intégration
- [ ] HTML sémantique et accessible
- [ ] CSS/SASS organisé et modulaire
- [ ] Responsive design (mobile-first)
- [ ] Images optimisées
- [ ] Fonts chargées correctement
- [ ] Icônes intégrées
- [ ] Validation HTML/CSS
- [ ] Performance optimisée

---

**Auteur:** [Votre nom]  
**Date:** 2026-04-21
