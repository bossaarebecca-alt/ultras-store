# ⚽ ULTRAS STORE — Site de Vente Football

Site e-commerce complet pour la vente de maillots et chaussures de football.

## 🚀 Lancer en local

```bash
# Option 1 : Ouvre directement le fichier
open index.html

# Option 2 : Serveur local
npx serve .
# → http://localhost:3000
```

## 📦 Pousser sur GitHub

```bash
# 1. Initialiser Git
git init
git add .
git commit -m "🚀 Initial commit - ULTRAS STORE"

# 2. Créer le repo sur GitHub
# → Va sur https://github.com/new
# → Nomme ton repo "ultras-store"
# → Ne coche PAS "Initialize this repository"

# 3. Connecter et pousser
git remote add origin https://github.com/TON_USERNAME/ultras-store.git
git branch -M main
git push -u origin main
```

## 🌐 Déployer sur Netlify (GRATUIT)

### Option A — Drag & Drop (le plus simple)
1. Va sur https://netlify.com
2. Connecte-toi / Crée un compte
3. **Glisse-dépose** ton dossier `footstore` sur la page d'accueil
4. ✅ Ton site est en ligne en 30 secondes !

### Option B — Via GitHub (auto-déploiement)
```bash
# 1. Connecte Netlify à ton repo GitHub
# → https://app.netlify.com/start
# → Clique "Import from Git"
# → Sélectionne ton repo "ultras-store"

# Settings :
# Build command  : (laisser vide)
# Publish dir    : . (ou laisser vide)

# 2. Clic "Deploy" → Site en ligne !
# 3. À chaque git push → Netlify redéploie automatiquement
```

## 🛠️ Structure du projet

```
ultras-store/
├── index.html      # Site complet (HTML + CSS + JS)
└── README.md       # Ce fichier
```

## ✨ Fonctionnalités

- 🏪 Catalogue maillots (50+ clubs)
- 👟 Catalogue chaussures de foot
- 🛒 Panier interactif avec sidebar
- 🔍 Filtres par ligue (Ligue 1, Premier League, La Liga, Afrique)
- 📱 Design responsive mobile
- 💚 Thème sombre professionnel
- 💰 Prix en FCFA
- 🔔 Notifications d'ajout panier

## 🎨 Technologies

- HTML5 / CSS3 pur
- JavaScript vanilla
- Google Fonts (Bebas Neue + Barlow)
- Aucune dépendance externe !
