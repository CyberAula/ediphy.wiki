In this project we use node.js and npm in order to manage our dependencies and run the dev server.
The project is based on 2 React apps: the **editor** and the **visor** (viewer). Both are run in a webpack-dev-server that makes coding easier by hot loading the new changes in the browser without needing to reload the page or transpile the files by hand.
 
The **editor** additionally uses Redux for managing the application's state in a centralized way. This same state is inherited by the **visor**, which does not need Redux since the **visor** is read-only. 

The folder structure of the project is as follows:
 

````
dali_editor
├── _editor
|  ├── components
|  └── containers
├── _visor
|  ├── components
|  └── containers
├── common
├── core
|  ├── editor
|  ├── scorm
|  └── visor
├── dali_server
├── dist
|  ├── images
|  ├── js
|  └── lib
├── doc
├── locales
├── plugins
├── reducers
├── sass
└── webpack_plugins

````

### **`_editor`**
In the ***editor*** folder you can find the React components that make up the **editor** app. There are 2 subdirectories (`containers` and `components`), that contain all the different components with very descriptive names that make it very easy to find out to which part of the application they correspond. 
In the section **Components** you can explore each component in detail. 
 
The root component is `ReduxProvider.jsx`, where the app is initialized, connected to redux and also where the initial state is importe. 

### **`_visor`**
Thid folder is the viewer's equivalent to the previous one. The most important component is `Visor.jsx` that, although it's rendered in the Editor, it contains the `iframe` that holds the ***visor*** React app.  The `EditorVisor.jsx`is the actual root component of the ***visor*** application.

### **`common`**
In this directory you can find JS (ES6) files common to the whole project.
En este directorio se encuentran ficheros Javascript (ES6) comunes a todo el proyecto:

   - `actions.es6`: Redux actions
   - `common_tools.es6`: Recurring functions that are used throughout the application (aspect ratio, fullscreen...)
   - `constants.es6`: It defines different text constants, mainly the prefixes that are used internally to differentiate between pages, docs, boxes, marks...
   - `utils.es6`: Recurring functions in order to manipulate or retrieve information from the application state
### **`core`**
Here is where the core of the project is placed, which enables the functionality of rendering plugin-based content.

 
   - **`editor`**
     - `base_plugin.es6`: Clase base JavaScript para la creación de plugins.
     - `main.es6`: Eje central del editor, unifica todas las distintas partes de la configuración
     - `plugins.es6`: Contiene las funciones necesarias para gestionar la renderización de plugins.
     - `visor_entrypoint.es6`: Pasa la información necesaria del editor al visor
   - **`visor`**
     - `base_plugin.es6`: Clase base JavaScript para la creación de plugins en modo visualización.
     - `main.es6`: Contiene la funcionalidad de exportar la aplicación en formato ZIP
     - `plugins.es6`: Contiene las funciones necesarias para gestionar la renderización de plugins en el visor.
   - **`scorm`**
     - `main.es6`: Contiene la funcionalidad de exportar la aplicación en formato SCORM (ZIP)
     - `scorm_wrapper.es6`: Contiene la API de SCORM convertida a formato ES6.
     - `scorm_utils.es6`: Se trata de una segunda API que hace uso de la API de SCORM para crear funciones de más alto nivel para gestionar las puntuaciones y demás atributos de SCORM del curso.
   - `api.es6`: Contiene la API de plugins mediante la que se integran estos con los eventos de React
   - `config.es6`: Configuración general de development del proyecto
   - `config_production.es6`: Configuración de producción del proyecto

### **`dali_server`**
Se trata de un servidor para emplear en desarrollo y probar la funcionalidad de guardar/abrir un curso desde un servidor remoto.
Se define en `server.js` y el estado se guarda en formato JSON (`config.json`).

### **`dist`**
Es el directorio 'público', por así decirlo. Aquí se encuentran los archivos accesibles desde el servidor de desarrollo y se generan los bundles para producción. También aquí se encuentran las imágenes y scripts que no se han incluído en el bundle de la aplicación. Entre estos últimos destaca el editor [CKEditor](https://ckeditor.com/) que empleamos para la edición de texto en la aplicación.

### **`doc`**
En este directorio se encuentra la documentación del proyecto. Se trata de otra aplicación React que carga las páginas de la [WIKI del proyecto](https://github.com/ging/DALI_EDITOR/wiki). El árbol de contenido se define en `src/content.es6` y se especifica la URL de la página de la wiki de la que se debe obtener el contenido.

### **`locales`**
En `locales` se gestiona la internacionalización del proyecto y se definen todas las cadenas de texto traducidas. Por el momento la aplicación se ofrece en inglés y castellano.
Toda la aplicación tiene acceso a la librería **i18next**. Los desarrolladores de plugins pueden definir sus cadenas de texto propias para su plugin en concreto, creando una carpeta `locales` con ficheros `en.js` y `es.js`, pero la carpeta `locales` del directorio raíz es para cadenas de texto de uso general.

Para importar la librería de traducción es necesario añadir la siguiente línea al principio del fichero javascript en el que deseemos usarla:
```javascript
import i18n from 'i18next';
```

 Un ejemplo de uso es el siguiente:
```javascript
i18n.t("clave")
```

En nuestros ficheros de `locales` habríamos definido previamente el valor en cada idioma de para la clave dada.

### **`plugins`**
En esta carpeta se incluyen los directorios de cada uno de los plugins que contendrá la aplicación. En la sección de plugins de la documentación se concreta más la estructura del directorio de cada plugin.

### **`reducers`**
Se trata de la carpeta que incluye las funciones reductoras de Redux. En la sección de la documentación correspondiente a Redux se puede averiguar mas sobre el tema.

### **`sass`**
Como motor de CSS empleamos SASS. Esta carpata contiene los estilos generales de la aplicación. Como ya se mencionó antes, los componentes de React tienen cada uno su propia hoja de estilos (.scss) definida junto al componente.

### **`webpack_plugins`**
Contiene plugins customizados para webpack, como el que crea los ZIPs para la exportación dinámicamente, o el que incluye las dependencias de los plugins en el mismo `node_modules` que las dependencias generales de la aplicación.






