# 115 HD Wallpapers — Site statique hors-ligne

<!-- bloc-github:debut -->
> 📦 **Dépôt GitHub de la collection « 115_HD_Wallpapers »** — fichiers texte uniquement ; les médias restent sur le site.

- 🌐 **Site en ligne** : <https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/115_HD_Wallpapers/index.html>
- 💾 **En local** : copiez le dossier complet (avec les médias) et double-cliquez sur `index.html`.

## 📁 Contenu du dossier

| Dossier | Contenu (premier niveau) |
|---|---|
| racine | HTML : 1 · autres : 1 · sous-dossiers (non versionnés) : 3 |
| `images/` | sous-dossiers (non versionnés) : 1 |
| `musique/` | HTML : 2 · audio : 7 |
| `thumbnails/` | sous-dossiers (non versionnés) : 1 |

## 🚫 Ce que ce dépôt GitHub contient (et ne contient pas)

- Seuls les **fichiers texte** (HTML, CSS, JS, JSON, Markdown, TXT, scripts) de la racine et des sous-dossiers directs sont versionnés, 10 Mo maximum par fichier.
- **Ne sont pas versionnés** : images, audio, vidéos, polices, curseurs, PDF et ebooks, archives, exécutables, ainsi que tous les sous-dossiers de 2e niveau et plus.
- Un clone du dépôt ne contient donc pas les médias : la consultation complète se fait en ligne ou avec une copie locale du dossier.
<!-- bloc-github:fin -->


Site HTML/CSS/JS pur, sans framework, navigable hors-ligne depuis `file://`. Thème sneakers (blanc, rouge, noir, bleu). Interface en français.

## Structure

```
/index.html                                  ← accueil racine
/images/115_HD_Wallpapers/
    index.html                               ← wallpapers 1–50
    page-2.html                              ← wallpapers 51–100
    page-3.html                              ← wallpapers 101–115
    *.jpg / *.JPG / *.jpeg                   ← 115 fonds d'écran HD
/thumbnails/115_HD_Wallpapers/
    index.html                               ← vignettes 1–50
    page-2.html                              ← vignettes 51–100
    page-3.html                              ← vignettes 101–115
    *.jpg                                    ← 115 miniatures
/musique/
    index.html                               ← page liste audio
    player.html                              ← lecteur popup persistant
    Musique (1).mp3 … Musique (7).mp3        ← 7 pistes MP3
/README.md                                   ← ce fichier
```

## Ouvrir localement

1. Ouvrir `index.html` à la racine du dossier dans un navigateur récent (Chrome, Firefox, Edge).
2. Double-clic suffit : le site fonctionne sans serveur HTTP, aucun build, aucune installation.
3. Internet n'est pas requis. Les ressources externes (CSS/JS distants, favicon) sont chargées si dispo, mais leur échec ne casse rien.

## Fonctionnalités

### Barre d'outils (toutes pages)
Une seule ligne centrée en haut contenant, dans l'ordre :
- **♪ Musique** — ouvre le lecteur audio dans une fenêtre indépendante (popup nommée `hdwp_musique`). L'audio continue de jouer même quand vous naviguez entre les pages.
- **𝓐 Police** — cycle entre 5 polices (calligraphique par défaut, Georgia, Arial, Courier New, Impact). Choix persisté via `localStorage`.
- **⌂ Accueil** — retour à l'index racine.
- **☀ / ☾ Mode clair/sombre** — bascule thème. État persisté via `localStorage`.

### Menu social
Centré sous le haut de chaque page : Pinterest, Flickr, Tumblr, X, YouTube. Liens externes (cible `_blank`, `rel="noopener"`).

### Galeries média
- Grille adaptative (CSS Grid `auto-fill`).
- Sous chaque image : nom de fichier, taille (Ko / Mo), dimensions (largeur × hauteur en pixels, sondées au chargement).
- Mises en page distinctes par page (grille standard, masonry colonnes, cartes larges, vignettes rondes, tuiles compactes).
- **Lightbox** : clic sur une image → overlay plein écran. Navigation suivant / précédent via flèches `←` `→` ou boutons. Fermeture via `Échap`, bouton ✕, ou clic à l'extérieur.

### Lecteur musique
- Page `/musique/index.html` : liste des 7 MP3 avec lecteur HTML5 par piste, taille et durée affichées.
- Popup `/musique/player.html` : ouvert via le bouton **♪ Musique**, persiste pendant la navigation.
- Pas de lecture automatique. Une seule piste à la fois (pause auto sur les autres).

### Pagination
Galeries > 50 médias scindées en pages reliées explicitement (boutons Précédent / Suivant + numéros 1, 2, 3).

## Charte visuelle

- Couleurs : blanc, rouge (`#e63946`), noir (`#0a0a0a`), bleu (`#1d4ed8`).
- Motifs sneakers : bandes type lacets (`.laces`), bordures cousues, formes mesh, clip-path losange/trapèze sur les cartes d'accueil.
- Animations légères : fade-in, slide-in, scale au survol. Pas d'excès.
- Chaque page possède une mise en page distincte (pas de clone visuel).

## Ressources externes

Injectées en `<head>` de chaque page :
- `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Site_Web/style.css`
- `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Site_Web/basedusite.css`
- `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Site_Web/script.js`
- `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Site_Web/menu.js`
- Favicons : `favicondepascal.png` / `favicondepascal.ico`

Toutes ces ressources échouent silencieusement si Internet est indisponible (`onerror="this.remove()"`) — le site reste pleinement fonctionnel grâce au CSS et JS embarqués inline.

## Curseurs

Aucun dossier curseurs (`.cur` / `.ani`) n'est présent dans ce projet. Si vous en ajoutez :
- Placez les fichiers dans `/curseurs/`.
- Pour installer un curseur sous Windows : **Paramètres → Périphériques → Souris → Paramètres supplémentaires de la souris → onglet Pointeurs**, puis **Parcourir** pour sélectionner le `.cur` / `.ani`.
- Téléchargement individuel : **Clic droit → Enregistrer le lien sous**.

## Notes techniques

- Encodage UTF-8.
- Tous les liens entre pages locales sont relatifs.
- Compatibilité testée : Chrome, Firefox, Edge versions récentes.
- Persistance audio : la popup est nommée `hdwp_musique` et conserve son état entre les navigations.
- Le contrôle de dimensions image se fait à la volée via `Image.naturalWidth/Height` après chargement (pas de probing serveur).

## Récapitulatif des pages produites

| Page                                                   | Contenu                          |
|--------------------------------------------------------|----------------------------------|
| `/index.html`                                          | Accueil + grille sections        |
| `/images/115_HD_Wallpapers/index.html`                 | Wallpapers 1–50                  |
| `/images/115_HD_Wallpapers/page-2.html`                | Wallpapers 51–100 (masonry)      |
| `/images/115_HD_Wallpapers/page-3.html`                | Wallpapers 101–115 (cartes 16:9) |
| `/thumbnails/115_HD_Wallpapers/index.html`             | Miniatures 1–50 (vignettes rondes)|
| `/thumbnails/115_HD_Wallpapers/page-2.html`            | Miniatures 51–100 (tuiles)       |
| `/thumbnails/115_HD_Wallpapers/page-3.html`            | Miniatures 101–115 (cartes large)|
| `/musique/index.html`                                  | 7 pistes MP3 listées             |
| `/musique/player.html`                                 | Lecteur popup persistant         |
| `/README.md`                                           | Ce fichier                       |

— Site statique 100 % hors-ligne — © Pascal Delfosse
