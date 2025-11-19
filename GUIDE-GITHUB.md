# 🚀 Guide rapide : Mettre le site sur GitHub

## Étape 1 : Créer un compte GitHub (si vous n'en avez pas)
- Aller sur https://github.com
- Créer un compte gratuit

## Étape 2 : Créer un nouveau dépôt
1. Cliquer sur le **+** en haut à droite → "New repository"
2. Nommer le dépôt : `rt-couverture-80` (ou autre nom)
3. Cocher **"Public"** (important pour GitHub Pages gratuit)
4. **Ne pas** cocher "Initialize with README"
5. Cliquer sur **"Create repository"**

## Étape 3 : Uploader les fichiers

### Méthode A : Via l'interface GitHub (plus simple)
1. Sur la page de votre nouveau dépôt, cliquer sur **"uploading an existing file"**
2. Glisser-déposer tous les fichiers :
   - ✅ `index.html`
   - ✅ `styles.css`
   - ✅ `logo.png`
   - ✅ Le dossier `img/` (avec toutes les images à l'intérieur)
   - ✅ `.gitignore`
   - ✅ `README.md`
3. Cliquer sur **"Commit changes"**

### Méthode B : Avec Git (si installé)
Ouvrir PowerShell dans le dossier du projet et exécuter :
```powershell
git init
git add .
git commit -m "Site RT Couverture 80"
git branch -M main
git remote add origin https://github.com/VOTRE-USERNAME/rt-couverture-80.git
git push -u origin main
```

## Étape 4 : Activer GitHub Pages
1. Dans votre dépôt GitHub, aller dans **"Settings"** (Paramètres)
2. Menu de gauche → **"Pages"**
3. Sous **"Source"** :
   - Sélectionner **"Deploy from a branch"**
   - Branche : **"main"**
   - Dossier : **"/ (root)"**
4. Cliquer sur **"Save"**
5. Attendre 1-2 minutes

## Étape 5 : Obtenir le lien
Votre site sera accessible à :
```
https://VOTRE-USERNAME.github.io/rt-couverture-80/
```

**Remplacez `VOTRE-USERNAME` par votre nom d'utilisateur GitHub**

## 📧 Partager avec le client
Envoyez simplement ce lien au client pour qu'il puisse voir l'aperçu du site !

---

💡 **Astuce** : Si vous modifiez le site plus tard, il suffit de :
- Uploader les nouveaux fichiers (méthode A)
- OU faire `git add .`, `git commit -m "..."`, `git push` (méthode B)
- Le site se mettra à jour automatiquement en quelques minutes

