# Widgets

## Vues
- MainWindow
  - Responsable de l'élément actuellement sélectionné.
  - `onSelectedChange` : event invoqué quand l'élément sélectionné est modifié.
- Gallery
  - Responsable d'appeler le service d'indexation des fichiers.
  - Contient la collection avec toutes les images.
  - `onRequestSelect` : event qui fournit l'image sélectionnée.
  - `onRequestOpen` : event qui fournit l'image ouverte.
  - `setSelect()`
  - `refreshModel()`
- Inspector
  - `onModelChanged` : event invoqué quand le modèle de l'élément sélectionné est modifié.
  - `refreshModel()`
- ImageViewer
  - `onRequestForward`
  - `onRequestBackward`
  - `onModelChanged`
  - `refreshModel()`

## Widgets simples
- GalleryTabHeader
- GalleryTabContent
- OverlayContainer
- Overlay

# Description du système d'overlay

L'OverlayContainer fournis plusieurs ancrage :
- Top-right
- Right-horizon
- Left-horizon
- Bottom-center

Un overlay contient uniquement une icône.