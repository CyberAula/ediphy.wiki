Si deseas crear tu propio plugin, estás en la sección correcta de la documentación. Puedes basarte en los ya existentes para poder crear el tuyo propio.
Es muy fácil tomar componentes de React ya existentes e integrarlos en la aplicación como plugins.

### Preparación del entorno
Para crear un nuevo plugin utiliza la CLI de Ediphy. Para ello sigue los siguientes pasos:

1. Desde el directorio del proyecto ejecuta el siguiente comando:
` yarn run create-plugin "Nombre Del Plugin"`
Esto creará una nueva carpeta dentro del directorio `plugins` llamada `NombreDelPlugin`, que contiene todos los ficheros que se necesitan.

2. Para añadir el plugin a Ediphy, lo único que hay que hacer es incluirlo en la lista `pluginList` del fichero **~/core/config.es6**.

    ```
    #~/dist/core/config.es6
    ...
    sections_have_content: false,
    pluginList: [
      'BasicImage',
      'BasicText',
      'RichText',
      'BasicVideo',
      'Youtube',
      'Webpage',
      'CajasColor',
      'Container',
      'NombreDelPlugin', // ESTE ES EL PLUGIN QUE SE ACABA DE CREAR
    ],
    availableLanguages:[
      'en',
      'es'
    ]
    ...
    ```



El plugin que se crea es un plugin simple que muestra un div con el texto "Hello Ediphy". Si se observa la plantilla, se puede combrobar que la segunda palabra de este texto está ligada al estado del plugin, pudiendo configurarse desde la toolbar.

Este plugin debe usarse como un punto de partida para plugins más complejos. El comando lanzado también crea una carpeta para traducciones (`locales`), de momento español e inglés, y otra para la plantilla de visualización.

El comando también permite especificar una serie de acciones, como la categoría a la que pertenece el plugin (ejemplo: `yarn run create-plugin "Nombre Del Plugin" category text`), si es un plugin enriquecido  (`yarn run create-plugin "Nombre Del Plugin" category text rich`) o si no necesita una plantilla de visualización (`yarn run create-plugin "Nombre Del Plugin" no-visor`).
En las demás secciones de la documentación podrás conocer el significado de estas opciones.

La estructura de directorios que crea el comando de la CLI es la siguiente:

    ```
    PROJECT_DIR/plugins
     └── <NombreDelPlugin>
        ├── <NombreDelPlugin>.js
        ├── locales
        |  ├── en.js
        |  └── es.js
        └── visor
           └── <NombreDelPlugin>.js

    ```

En la sección ***Configuración*** aprenderás a customizar el plugin para lograr la funcionalidad que deseas.