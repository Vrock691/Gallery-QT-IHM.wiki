# Fils d'exécution

> - (*Fonctionnalité en considération ?*)
> - Fonctionnalité prévue
> - [ ] Fonctionnalité à faire
> - [x] Fonctionnalité implémentée

## `MainWindow`
- [ ] Lancement de l'application
  - [ ] `IndexationService.indexFiles()`
  - [ ] `SerialisationService.deserializeImageModels()`
  - [ ] Union des imageModels, en gardant ceux de l'indexation uniquement s'ils n'apparaissent pas parmi ceux de la déserialisation.
  - [ ] Affiche la galerie.
  - [x] Affiche l'inspecteur.
  - [ ] Initialisation du `imageModel` sélectionné : `_selected = nullptr`.

## `Gallery`
- Constructeur `Gallery(vector<ImageModel>, vector<TabModel>)`
  - `SerialisationService.deserializeTabModels()`
  - Ajout de TabManager.
    - [ ] Ajoute un onglet vide s'il n'y en a pas.
  - [ ] `Gallery.openTab(0)`.

- [ ] `onRequestSelect` args: `(ImageModel* imageModel)`
  - [ ] `MainWindow` : Met à jour `_selected`.
  - [ ] `MainWindow` : `Gallery.setSlected(ImageModel* imageModel)`.
  - [ ] `MainWindow` : `Inspector.setSlected(ImageModel* imageModel)`.

- [ ] `onRequestSetCurrentTab` args: `(TabModel* tabModel)`
  - [ ] `MainWindow` : Met à jour `_currentTab`.
  - [ ] `MainWindow` : `Gallery.setCurrentTab(TabModel* imageModel)`.
  - [ ] `MainWindow` : `Inspector.setCurrentTab(TabModel* tabModel)`.

- [ ] `Gallery.setCurrentTab(TabModel* imageModel)`
  - [ ] `Gallery.openTab(currentTabId)`

- `onRequestOpen`
  - ...

- [ ] `refreshModel()`
  - [ ] `Gallery.openTab(currentTabId)`

- [x] `openTab(tabId)` (private)
  - [x] *temp : affiche toutes les images, sans ordre particulier.*
  - Reset des `imageCell` présentes (uniquement si besoin).
  - Création de la liste d'`ImageModel` selon les règles de l'onglet (on demande à TabManager de retourner les images filtrées et triées, en lui passant la liste de toutes les images).
  - Affichage des `imageCell`.

- [ ] `setSelected(imageModel)`
  - [ ] Mettre le style selected sur l'imageCell correspondante.

## `Inspector`
- [x] `setSelected(ImageModel*)`
  - [x] Affiche les informations du modèle.

- [ ] `setCurrentTab(TabModel*)`
  - [ ] Affiche les informations du modèle.

- [ ] `onModelChanged`
  - [ ] `MainWindow` : `Gallery.refreshModel()`

- [x] `refreshModel()`
  - [x] Actualise les informations du modèle.

## `ImageViewer`
- `onRequestForward`
  - ...

- `onRequestBackward`
  - ...

- `setSelected(ImageModel)`
  - Affichage de l'image

## `SerialisationService`
  - [x] `serializeImageModel(ImageModel imageModel)`
  - [x] Serialisation de la classe, et enregistrement dans le dossier de configuration

- `serializeTabModel(TabModel tabModel)`
  - [ ] `serializeTabModel(TabModel tabModel)`
  - [ ] Serialisation de la classe, et enregistrement dans le dossier de configuration

- `deserializeImageModels()`
  - [x] Déserialisation des imageModels enregistrés dans le dossier de configuration et renvoi d'un vecteur d'imageModel

- `deserializeTabModels()`
  - [ ] Déserialisation des tabModels enregistrés dans le dossier de configuration et renvoi d'un vecteur de TabModel

## `IndexationService`
- [x] `indexFiles(string path)`
  - [x] Récupère récursivement toutes les images dans le dossier `path`.
  - [x] Retourne des modèles pour ces images.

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

# QTabWidget
Il est possible d'ajouter dynamiquement des tab avec le code :
```cpp
MainWindow::MainWindow(QWidget *parent) :
    QMainWindow(parent),
    ui(new Ui::MainWindow)
{
    ui->setupUi(this);
    MyTabPage *myNewTab = new MyTabPage;
    ui-> myTabWidget ->removeTab(0);
    ui-> myTabWidget ->addTab(myNewTab, tr("name"))
    myNewTab->functionDeclaredInMyTabPage (); //access parameters of myNewTab
}
```
Source : StackOverFlow

Pour supprimer
[removeTab](https://doc.qt.io/qt-6/qtabwidget.html#removeTab)

Lien vers la doc : [QTabWidget](https://doc.qt.io/qt-6/qtabwidget.html)

# TabModel

Système de filtrage avec IFilter et IOrderer. Tout les deux implémentent respectivement une méthode isAcceptable() et compare()  

# Sérialisation en C++
Il est possible d'en faire (voir exemple d'utilisation sur le lien)
[Exemple de sérialisation](https://www.geeksforgeeks.org/cpp/serialize-and-deserialize-an-object-in-cpp/)

# QComboBox
On peut utiliser les propriétés existant pour les personnaliser à notre guise : ajouter des items à partir d'une liste.  

Lien vers la doc : 
[QComboBox](https://doc.qt.io/qt-6/qcombobox.html)
