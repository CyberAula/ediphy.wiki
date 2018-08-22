Next, we will talk about all the created components and the relationship among them. Click on the code icon of each of them in order to explore their detailed props.
## Editor
Components that belong to the editor
### Containers
Container components that display other components
##### EditorApp
It is the main component, ancestor of the rest of them and the only one that implements Redux's functions. It is worth noting its method **componentDidMount**, where the majority of the API events are handled. For instance, in this method plugins are loaded and updated after the user's interaction.

##### DevTools
Redux developer tools. This component appears as a collapsible sidebar. It displays all the thrown actions and the state after each one if them.
Its docs can be found [here](https://github.com/gaearon/redux-devtools);

##### ReduxProvider
It is the root component where `EditorApp` is declared and the connection with Redux is made. Also, here is where the application's initial state is defined

### Components
Specific components
#### Autosave
##### AutoSave
It handles the periodic automatic saving of the user's changes in the remote server.
<!-- AutoSave -->

#### Canvas
Components that display the course content

##### EditorCanvas
Represents the space where the content of the chosen view is displayed.
It decides whether it renders a `EditorCanvasSli` or a `EditorCanvasDoc`.
<!-- EditorCanvas -->

##### EditorCanvasDoc
It is a canvas for document pages. It has a `EditorBoxSortable` where all the `EditorBox`  plugins are displayed.
<!-- EditorCanvasDoc -->

##### EditorCanvasSli
It is a canvas for slide pages. It is similar to `EditorCanvasDoc` but mantains the aspect ratio and it has floating content that scales with the page.
Furthermore, it is prepared to receive plugins, so when plugins are dragged from  `PluginRibbon`, it activates by showing visual aid for you to drop it.
<!-- EditorCanvasSli -->

##### SnapGrid
Grid for snapping elements in slides
<!-- SnapGrid -->


##### EditorHeader
It shows the title of the current view. It has a title by default, but the user is encouraged to change it. In this component, one can also show the course title, subtitle, page number, etc.
<!-- EditorHeader -->

##### CVInfo
In a contained view, it shows information regarding its origin: page, plugin, mark
<!-- CVInfo -->

##### EditorBoxSortable
It is a special kind of `EditorBox` (in the state one can barely differentiate them) that is automatically added when a document is created. It cannot be moved or resized. It is placed at the top of the view, occupying all the available width and growing downwards when content is place inside. Also, each cell is a plugin container (**sortableContainer**) that can be reordered. The goal is creating the illusion of working with a document, since all the content grows towards the bottom oh the page.
It is also prepared to receive plugins from `PluginRibbon`, which then turn into `EditorBox`. This case is more complex than `EditorCanvasSli`, since any of the cells (**sortableContainer**) can receive plugins from the ribbon or from another cell.
<!-- EditorBoxSortable -->

##### EditorBox
It is the most important and complex component by far. It is in charge of rendering the plugin template and thus there are lots of parts conditioned to the plugin type. For instance, if the plugin is a text plugin, it needs to handle the instance of CKEditor when editing. Also, it holds all the logic of the application in order to allow changes in position or size.
<!-- Por si no fuera suficiente, debido a la posibilidad de crear plugins dentro de plugins, tiene que ser capaz de crear dentro de si un contenido que no sabe cuál es. Esto se consigue gracias al método **renderChildren** que recorre el JSON devuelto de la plantilla del plugin, creando los elementos HTML que corresponda, y cuando se encuentra con un `<plugin />`, crea un `PluginPlaceholder` que recibe todas las "props" necesarias.-->
<!-- EditorBox -->

##### PluginPlaceholder
It is in charge of painting `EditorBox` inside other `EditorBox` whenever there is a plugin inside another plugin, following the same cell system as in **sortableContainers** in  `EditorBoxSortable`. As of now, it is not being used by any of the available plugins.
<!-- PluginPlaceholder -->

##### EditorShortcuts
It is a floating menu that provides shortcuts for editing in a faster and more conveninet way the selected `EditorBox`. Since it is a floating component, it must recalculate its position every time a box is moved or resized.
<!-- EditorShortcuts -->

#### Carrousel
Components that are in charge of the document navigation
##### EditorCarousel
Placed at the left of the screen, it is a navigation menu for switching among the different views. It can be hidden.
<!-- EditorCarousel -->

##### CarouselList
Child of `EditorCarrousel`. It displays the document content as a tree list. It has controls for adding new views and deleting the existing ones. List elements can be moved around in order to change the document's structure.
<!-- CarouselList -->

##### CarouselButtons
Buttons for the edition of the elements in the index
<!-- CarouselButtons -->

##### CarouselHeader
Carousel's header, containing the document's title and the expand/collapse buttons
<!-- CarouselHeader -->

##### Section
It shows the section name in the index and all the views that hang from that section. It can be collapsed or expanded.
<!-- Section -->

##### EditorIndexTitle
It shows the title of each element in the index allowing for an  in-place edition by double-clicking it.
<!-- EditorIndexTitle -->

##### TemplatesModal
Component for creating a slide from a list of templates
<!-- TemplatesModal -->

##### TemplateThumbnail
Component for rendering a template thumbnail
<!-- TemplateThumbnail -->

#### Clipboard
##### Clipboard
Component for managing the clipboard
<!-- Clipboard -->

#### Common
Generic components that are used throughout the whole project
##### Alert
Custom alert system. It is configurable so it can replace the browser default alert system (prompt, alert, confirm...)
<!-- Alert -->

##### ColorPicker
Custom color picker that allows for alpha transparency selection too.
<!-- ColorPicker -->

##### FileInput
It renders an area for dropping files from the user's computer and uploading them.
<!-- FileInput -->

#### Exit Modal
##### ExitModal
Modal for reminding saving before exiting
<!--Exit Modal-->

#### External Provider
This folder contains all the logic and views for uploading files and searching them in different APIs.
##### FileModal
It is the main component of the section. Its logic is divided into 2 files: `FileHandlers.es6` and `APIProviders.es6`. The first determines the admitted file types and what are the actions associated with them. The latter contains all the different options for retrieving content: Uploading, User library and different APIs.
<!-- FileModal -->

##### YoutubeComponent
This is an example of a content API integrated in Ediphy. Each one of them has its own particularities but they are very similar to one another,
<!-- YoutubeComponent -->

##### ExternalDropzone
Component that provides a drop area as a file input
<!-- ExternalDropzone -->

##### ImageComponent
Component that provides a thumbnail for the different APIs
<!-- ImageComponent -->

##### SearchComponent
Component that provides a search area for the different APIs
<!-- SearchComponent -->

##### ToolbarFileProvider
Component that provides a button to access the content library in the plugin toolbars
<!-- ToolbarFileProvider -->

##### PDFHandler
Component in charge of handling the PDF importing and rendering.
<!-- PDFHandler -->


#### Joyride
##### EdiphyTour
Component that presents an interactive guide to Ediphy
<!-- EdiphyTour -->

#### Navbar
Top navigation bar
<!-- Navbar -->

##### EditorNavBar
It is the bar placed at the top of the page. It contains a series of basic buttons (preview, save, import, etc...) and a plugin selector by category. Depending on the category selected, `PluginRibbon`  will display a different set of plugins.
<!-- EditorNavBar -->

##### NavActionButtons
Contiene los botones de la parte superior derecha de la barra de navegación; con acciones como previsualizar, hacer/deshacer, etc.
<!-- NavActionButtons -->

##### NavDropdown
Contiene el menú desplegable de la parte superior derecha.
<!-- NavDropdown -->

##### PluginsMenu
Contiene una serie de botones básicos (previsualizar, guardar, importar, etc.) y un selector de plugins por categoría. En función de lo seleccionado, `PluginRibbon` mostrará unos u otros.
<!-- PluginsMenu -->

##### PluginRibbon
It is placed below `EditorNavBar`. It shows the plugins that exist in the selected category. They can be dragged to the canvas in order to create a new instance of a plugin.
<!-- PluginRibbon -->

##### GlobalConfig
Global Course configuration modal
<!-- GlobalConfig -->

##### ExportModal
Modal window for exporting the document to different formats, such as SCORM.
<!-- ExportModal -->

#### Plugin config modal

##### PluginConfigModal
It is a modal view in charge of showing what is specified in the plugin configuration template (if it has one)
<!-- PluginConfigModal -->
#### Toolbar

##### Toolbar
Placed at the right, it is the component in charge of painting the toolbar corresponding to the plugin or page selected.
<!-- Toolbar -->

##### PluginToolbar
Component in charge of rendering the buttons and controls for the plugin selected. It is rather complex, since the toolbar configuration for the plugins allows for it. Also, it automatically creates a series of buttons and panels in line with the specified configuration.
<!-- PluginToolbar -->

##### ViewToolbar
Similar to the previous component but for view toolbars.
<!-- ViewToolbar -->

##### GridConfigurator
Component automatycally included for each container in the toolbar of a `EditorBoxSortable`. It allows the user to configura the number and distribution of the cells of the container.
<!-- GridConfigurator -->

##### RadioButtonFormGroup
Radio input that displays buttons with *material-icons* as labels.
<!-- RadioButtonFormGroup -->

#### Rich plugins
Support components for enriched plugins (with marks that link to other views, sections or external URLs)

##### ContainedCanvas
The same as `EditorCanvas` but for contained views. A contained view can only be accessed through a mark in a rich plugin. It is kind of like a popup window that overlaps the main content.
<!-- ContainedCanvas -->

##### MarkCreator
It creates an *overlay* for dragging a mark from `EditorShortcuts` to its corresponding `EditorBox`.
<!-- MarkCreator -->

##### MarkEditor
It is similar to `MarkCreator`, but in this case it is a wrapper for marks that is mandatory to include in the rich plugin definition in order for them to be draggable.
<!-- MarkEditor -->

##### MarksList
It shows the mark list in the `PluginToolbar`
<!-- MarksList -->

##### RichMarksModal
Modal view that allows changes to be made to the behavior, position and color of the marks.
<!-- RichMarksModal -->

#### Server feedback
##### ServerFeedback
It is an alert popup that shows the remote server status when imoprting/saving a course manually.
<!-- ServerFeedback -->


## Visor
### Containers
Container components of the Viewer

##### Visor
Modal that shows the Viewer inside the editor. It contains an iframe that shows the Viewer's own React application
<!-- Visor -->
##### VisorApp
Es el componente raíz de la aplicación del visor. Es el equivalente a EditorApp en el visor.
It is the root component of the Viewer; the equivalent to `EditorApp` in the Editor.
### Components
Viewer's specific components

#### Canvas
Contiene los componentes equivalentes al canvas del editor pero adaptados al visor.
It contains similar components to the Editor's canvas that have been adapter to the Viewer.
<!-- Canvas -->

##### VisorCanvas
Similar to the Editor's Canvas (`EditorCanvas`), this component displays the course content in read-only mode.
<!-- VisorCanvas -->

##### VisorCanvasDoc
Equivalent to `EditorCanvasDoc`.
<!-- VisorCanvasDoc -->

##### VisorCanvasSli
Equivalent to `EditorCanvasSli`.
<!-- VisorCanvasSli -->

##### VisorBoxSortable
Equivalent to `EditorBoxSortable`.
<!-- VisorBoxSortable -->

##### VisorBox
Equivalent to `EditorBox`.
<!-- VisorBox -->

##### VisorContainedCanvas
Equivalent to `ContainedCanvas`.
<!-- VisorContainedCanvas -->

##### VisorHeader
Equivalent to `EditorHeader`.
<!-- VisorHeader -->

##### VisorPluginPlaceholder
Equivalent to `PluginPlaceholder`.
<!-- VisorPluginPlaceholder -->

#### Navigation
It contains the components to navigate through the course content in the Viewer.

##### VisorSideNav
Sidebar navigation bar. Equivalent to `CarrouselList` but withour edition buttons.
<!-- VisorSideNav -->

##### VisorNavSection
Equivalent to `Section`.
<!-- VisorNavSection -->

##### VisorPlayer
Buttons to navigate through the course as it were a *slideshow*.
<!-- VisorPlayer -->

##### ProgressBall
Circulo que se rellena si una página o sección ha sido completada por el usuario.
Circle that is filled if a page or section has been completed by the user.
<!-- ProgressBall -->


#### SCORM
Integration with SCORM. Ediphy provides the option of exporting the created courses in [SCORM](https://www.easy-lms.com/es/ayuda/centro-de-conocimiento-lms/que-es-scorm/item10195), the most well-known e-Learning format.
In the following releases we will introduce scorable exercises and the use of SCORM will make more sense. Meanwhile, our scoring method is through monitoring the number of pages read by the student
You can try the exported courses in any LMS that implements SCORM, such as  [Moodle](http://demo.moodle.net) or [SCORM Cloud](https://cloud.scorm.com/).
Most of the necessary configutation for a SCORM course is included in the course's **Global Configuration**.


##### GradeComponent
Invisible component that handles the SCORM Integration.
<!-- GradeComponent -->

##### GlobalScore
Component that shows the score in the top-lfet corner of the document.
<!-- GlobalScore -->

##### NavScore
Component that shows the score in the sidebar.
<!-- NavScore -->

##### Score
Component that shows the score of a page.
<!-- Score -->

##### SubmitButton
Component that shows a button to submit a quiz.
<!-- SubmitButton -->