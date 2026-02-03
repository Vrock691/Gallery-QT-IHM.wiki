# Fils d'exécution

- Lancement de l'application
  - Affichage de `mainwindow` avec la galerie activé.
  - Indexation des fichiers (*faire un cache ?*).
  - (*Affichage du progès de l'indexation ?*).
  - Récupération des fichiers modèles sérialisés.
  - Affichage des `imageCell`.
- `GalleryView.onRequestSelect`
  - ...
- `GalleryView.onRequestOpen`
  - ...
- `GalleryView.openTab(Tab)` (private)
  - ...
- `Inspector.setSlected(ImageModel)`
  - Affiche les informations du modèle
- `ImageViewer.onRequestForward`
  - ...
- `ImageViewer.onRequestBackward`
  - ...
- `ImageViewer.setSelected(ImageModel)`
  - Affichage de l'image

```mermaid

```

# Widgets

## Vues
- MainWindow
  - Responsable de l'élément actuellement sélectionné.
- Gallery
  - Responsable d'appeler le service d'indexation des fichiers.
  - Contient la collection avec toutes les images.
  - `onRequestSelect` : event qui fournit l'image sélectionnée.
  - `onRequestOpen` : event qui fournit l'image ouverte.
  - `setSelected(ImageModel)`
  - `refreshModel()`
- Inspector
  - `onModelChanged` : event invoqué quand le modèle de l'élément sélectionné est modifié.
  - `setSelected(ImageModel)`
  - `refreshModel()`
- ImageViewer
  - `onRequestForward`
  - `onRequestBackward`
  - `onModelChanged`
  - `setSelected(ImageModel)`
  - `refreshModel()`

## Widgets simples
- GalleryTabHeader
- GalleryTabContent
- OverlayContainer
- Overlay

# Description du système d'overlay

L'OverlayContainer fournis plusieurs ancrages :
- Top-right
- Right-horizon
- Left-horizon
- Bottom-center

Un overlay contient uniquement une icône.
