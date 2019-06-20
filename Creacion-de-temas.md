Ahora es posible crear temas para los recursos de EDiphy. Los temas permiten modificar los siguientes parámetros:
- Fuente
- Imágenes de fondo
- Imágenes predeterminadas
- Paleta de colores
- Plantillas 
- Reglas de estilo SCSS

Los temas permiten adaptar los recursos de la plataforma a cada público, de una manera eficiente y sencilla.

### Preparación del entorno
Para crear un tema plugin utiliza la CLI de Ediphy. Para ello sigue los siguientes pasos:

1. Desde el directorio del proyecto ejecuta el siguiente comando:
` yarn run create-theme "Nombre Del Tema"`
Esto creará la estructura del nuevo tema dentro de los directorios de la aplicación. 
2. Para añadir el tema a Ediphy, lo único que hay que hacer es incluirlo en la lista `themeList` del fichero **~/core/config.es6**.

    ```
    #~/dist/core/config.es6
    ...
    pluginList: [...],
    themeList: [
      'default',
      'orange',
      'basic',
      'polygon',
      'NombreDeltema', // ESTE ES EL TEMA QUE SE ACABA DE CREAR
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
PROJECT_DIR
  ├── common/themes/
  |  ├── <NombreDelTema>/
  |  |  └── definitions/
  |  |     └── <NombreDelTema>.js
  |  ├─- scss-files/
  |  |  └── <NombreDelTema>.scss
  |  └── css_importer.js
  └── dist/themes/<NombreDelTema>/
     ├── background_images/
     |  └── ... // LAS IMÁGENES DE FONDO SE COPIAN AQUÍ
     ├── ... // LAS IMÁGENES PREDETERMINADAS DEL TEMA SE COPIAN AQUÍ
     └── thumbnail.jpg 
```

En la sección ***Configuración*** aprenderás a customizar el plugin para lograr la funcionalidad que deseas.