# RT Couverture 80 - Site Web

Site vitrine pour RT Couverture 80, artisan couvreur à Amiens et dans la Somme.

## 🚀 Mise en ligne sur GitHub Pages

### Option 1 : Avec Git installé (recommandé)

1. **Installer Git** (si pas déjà installé) :
   - Télécharger depuis : https://git-scm.com/download/win
   - Installer avec les options par défaut

2. **Créer un dépôt sur GitHub** :
   - Aller sur https://github.com
   - Cliquer sur "New repository"
   - Nommer le dépôt (ex: `rt-couverture-80` ou `site-rt-couverture`)
   - Cocher "Public" (nécessaire pour GitHub Pages gratuit)
   - Ne PAS cocher "Initialize with README"
   - Cliquer sur "Create repository"

3. **Dans le terminal PowerShell** (dans le dossier du projet) :
   ```powershell
   git init
   git add .
   git commit -m "Initial commit - Site RT Couverture 80"
   git branch -M main
   git remote add origin https://github.com/VOTRE-USERNAME/NOM-DU-REPO.git
   git push -u origin main
   ```
   ⚠️ Remplacez `VOTRE-USERNAME` et `NOM-DU-REPO` par vos vraies valeurs

4. **Activer GitHub Pages** :
   - Aller sur votre dépôt GitHub
   - Cliquer sur "Settings" (Paramètres)
   - Dans le menu de gauche, cliquer sur "Pages"
   - Sous "Source", sélectionner "Deploy from a branch"
   - Choisir la branche "main" et le dossier "/ (root)"
   - Cliquer sur "Save"
   - Attendre quelques minutes
   - Votre site sera accessible à : `https://VOTRE-USERNAME.github.io/NOM-DU-REPO/`

### Option 2 : Sans Git (via interface GitHub)

1. **Créer un dépôt sur GitHub** (comme ci-dessus)

2. **Uploader les fichiers** :
   - Sur la page du dépôt, cliquer sur "uploading an existing file"
   - Glisser-déposer tous les fichiers du projet :
     - `index.html`
     - `styles.css`
     - `logo.png`
     - Le dossier `img/` avec toutes les images
     - `.gitignore`
     - `README.md`
   - Cliquer sur "Commit changes"

3. **Activer GitHub Pages** (comme dans l'option 1)

## 📁 Structure du projet

```
reno/
├── index.html          # Page principale
├── styles.css          # Styles CSS
├── logo.png            # Logo de l'entreprise
├── img/                # Dossier des images
│   ├── couverture.webp
│   ├── charpentier-80-1.webp
│   ├── travaux-de-zinguerie-de-toiture.webp
│   ├── demoussage-toiture-80.webp
│   ├── pose-de-velux-80-1.webp
│   ├── urgences-toiture-80-1-1.webp
│   └── ... (images des réalisations)
├── .gitignore
└── README.md
```

## 🔗 Partage avec le client

Une fois GitHub Pages activé, vous pouvez partager le lien :
```
https://VOTRE-USERNAME.github.io/NOM-DU-REPO/
```

## 📝 Notes

- Le site utilise Tailwind CSS via CDN
- Les icônes sont fournies par Lucide Icons
- Toutes les images doivent être au format WebP pour de meilleures performances
- Le site est entièrement responsive

