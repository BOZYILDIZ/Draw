# Draw — Tirage au sort (PWA)
Mini app HTML/CSS/JS qui tire au sort des éléments (prénoms, objets, plats) avec option sans répétition, historique et export. Installable comme **Web App** (PWA).

## Démo locale
Ouvrir `index.html` dans un navigateur moderne.

## Publication sur GitHub Pages
1. Pousser ces fichiers sur `main` du repo.
2. **Settings → Pages** → Source: *Deploy from a branch*, Branch: `main`, Folder: `/ (root)` → Save.
3. Ouvrir l'URL (ex: `https://bozyildiz.github.io/Draw/`).

### Installation en tant qu'app
- Chrome/Edge/Android: un bouton **« Installer l’app »** s’affiche.
- iOS/Safari: **Partager → Sur l’écran d’accueil**.

## Contenu
- `index.html` — App complète, responsive, stocke la liste en localStorage.
- `manifest.webmanifest` — Manifest PWA.
- `sw.js` — Service Worker, offline-first.
- `icons/` — Icônes PWA.

---
Généré le 2025-08-22 07:20:29.
