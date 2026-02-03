# Fils d'exécution

> - (*Fonctionnalité en considération ?*)
> - Fonctionnalité prévue
> - [ ] Fonctionnalité à faire
> - [x] Fonctionnalité implémentée

## `MainWindow`
- [ ] Lancement de l'application
  - [ ] Instancie les services.
  - [ ] `IndexationService.indexFiles()`
  - `SerialisationService.deserializeImageModels()`
  - `SerialisationService.deserializeTabModels()`
  - Union des imageModels, en gardant ceux de l'indexation uniquement s'ils n'apparaissent pas parmi ceux de la déserialisation.
  - [ ] Ajoute un onglet vide s'il n'y en a pas.
  - [ ] Affiche la galerie.
  - [ ] Affiche l'inspecteur.
  - [ ] Initialisation du `imageModel` sélectionné : `_selected = nullptr`.

## `Gallery`
- Constructeur `Gallery(vector<ImageModel>, vector<TabModel>)`
  - (*Affichage du progès de l'indexation ?*).
  - Ajout des onglets.
  - [ ] `Gallery.openTab(0)`.

- [ ] `onRequestSelect` args: `(ImageModel imageModel)`
  - [ ] `MainWindow` : Met à jour `_selected`.
  - [ ] `MainWindow` : `Gallery.setSlected(ImageModel imageModel)`.
  - [ ] `MainWindow` : `Inspector.setSlected(ImageModel imageModel)`.

- `onRequestOpen`
  - ...

- [ ] `refreshModel()`
  - [ ] `Gallery.openTab(currentTabId)`

- [ ] `openTab(tabId)` (private)
  - [ ] *temp : affiche toutes les images, sans ordre particulier.*
  - Reset des `imageCell` présentes (uniquement si besoin).
  - Création de la liste d'`ImageModel` selon les règles de l'onglet.
  - Affichage des `imageCell`.

## `Inspector`
- [ ] `setSlected(ImageModel)`
  - [ ] Affiche les informations du modèle.

- [ ] `onModelChanged`
  - [ ] `MainWindow` : `Gallery.refreshModel()`
  - [ ] `MainWindow` : `SerialisationService.serializeImageModel(imageModel)`

## `ImageViewer`
- `onRequestForward`
  - ...

- `onRequestBackward`
  - ...

- `setSelected(ImageModel)`
  - Affichage de l'image

## `SerialisationService`
- [ ] `serializeImageModel(ImageModel imageModel)`
  - [ ] Serialisation de la classe.

- `serializeTabModel(TabModel tabModel)`
  - ...

- `deserializeImageModels()`
  - ...

- `deserializeTabModels()`
  - ...

## `IndexationService`
- [ ] `indexFiles(string path)`
  - [ ] Récupère récursivement toutes les images dans le dossier `path`.
  - (*faire un cache ?*).
  - [ ] Retourne des modèles pour ces images.

# Services

Les services sont instanciés par `MainWindow` et ils y restent.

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
