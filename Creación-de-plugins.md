## Manual for plugin creation
If you want to create your own plugin, you're in the right section in the docs. You can use any existant plugin as a base to create your own plugin.
It is very easy to take react existant plugins and integrate them inside an aplication as plugins.

### Enviroment preparation

Before we start our plugin we need to create the folders and the files needed:

1. We create a folder inside the plugin in the following folder:
    `**~/dali/plugins/<PluginName>**`
2. Inside this folder <PluginName> we can create more folders, depending on the plugin design.
     - The _visor_ folder is used to store the plugin behaviour when is being visualized, previsualized or exporting it.
     - The _locales_ folder will store the translation files.
     - The _css_ folder will store the styles.
     - The _package.json_ will define the dependencies that will have external libraries, either npm packages or specific libraries downloaded inside the project.
3. To define the plugin behaviour, we will create a Javascript file with the same name <PluginName>, in general or inside the visor plugin folder (if we want the plugin to have that behaviour).

    _Typical plugin structure_

    ```
    dali_editor/plugins
     └── <PluginName>
        ├── <PluginName>.js
        ├── locales
        |  ├── en.js
        |  └── es.js
        └── visor
           └── <PluginName>.js

    ```

4. After creating the files and folders for our plugin we should say to DALI that is going to have a new plugin, for this we will go to the **~/core/config.es6** file and we add a new line with the plugin name in the _plujginList_ (all these lines should be separated by a comma except the last one).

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
      'ListaNumerada',
      'RelacionaAll'
    ],
    availableLanguages:[
      'en',
      'es'
    ]
    ...
    ```

Now we should have our enviroment prepared to create the plugin.

### Skeletal preparation:
After we prepare the enviroment the following task is to do is to place the plugin base structure and fil it. During this manual we will explain what is it for and what any function does. Every function that is nos used doesn't need to be declared.

#### Structure preparation for editor
```
export function <PluginName>(base){
  return{
    init: function(){
    },
    getConfig: function(){
    },
    getToolbar: function(){
    },
    getInitialState: function(){
    },
    getRenderTemplate: function(state){
    },
    getConfigTemplate: function(state){
    },
    afterRender: function(element, state){
    },
    handleToolbar: function(name, value){
    },
    _funciones auxiliares_: function(event, element, parent){
    }
  }
}
```

#### Structure preparation for visor
```
export function <NombreDelPlugin>(base){
  return{
    init: function(){
    },
    getRenderTemplate: function(state){
    },
    _funciones auxiliares_: function(event, element, parent){
    }
  }
}
```

## Plugin creation
### Plugin creation for the editor

Once we have the folder and the file structure we will fill every part of it.
We observe that our plugin recieves as parameter an object _base_. This makes reference to the base plugin that all the application plugins depend from. Basically we will need to use the methods ```getState```, ```setState``` and ```registerExtraFunction```, that we will see later on.

#### init
This method is used to initialized the neccesary parameters for the proper plugin behaviour. It is executed only once while the application is loading. An example is the register of the functions "extra" calling to ```base.registerExtraFunction(fn,alias)```, being _fn_ the reference to the function that we want to use and _alias_ an aditional parameter that will be used as an alias for the "extra"function in the functions selector. An example of this would be:
```
export function BasicImage(base) {
  return {
    init: function () {
      base.registerExtraFunction(this.imageClick, "click");
    },
    ...
    imageClick: function (element) {
      alert("Hi");
    }
  };
}
```

This way, the functiobn ```imageClick``` is registered so all the plugin can access it throught the click alias recieved as HTML parámeter from the plugin.

#### getConfig
Here we can set up the plugin. It is basically the only mandatory method (rest of them are in a higher or lower level optional). It should return an object with the configuration:
```
getConfig: function () {
  return {
    name: <PluginName>,
    displayName: Dali.i18n.t('PluginName'),
    category: 'image',
    aspectRatioButtonConfig: {
      location: ["main", "__sortable"],
      defaultValue: "checked"
    },
    icon: 'image'
  };
}
```
- **`name`**: it should be a text chain with <PluginName> we used all the time.
- **`displayName`** (optional): it is the name that will appear in the application and that the user will see. If it is not specified, it will be used **name**. A value from the translation files can be used using _Dali.i18n.t("key)_ being key the key assigned in this local files.
- **`category`** (optional): define which sections in the top bar should be added to. Takes one of the following values ("text", "image", "multimedia"). If none is assigned, it will have the value "text" by default, if the assigned is invalid, plugin won't appear.
- **`icon`** (optional): tells which icon will have next to the plugin name, it should be choosen from this list [iconos](https://material.io/icons/). By default it will be "fa-cogs" (which is an engine). In case iconFromUrl (the following) is true, any image from an url can be used instead.
- **`iconFromUrl`** (optional): a boolean value that allows to use images instead of icons in the icon option. By default, it is false.
- **`isRich`** (optional): it is a boolean value that gives you access to enriched plugins functionalities (still in development, see section "Enriched Plugins"). By default it is false.
- **`flavor`** (optional): tells which mode has been the plugin written, it can be either "plain" or "react. By default it is "plain" telling that it has been written using conventional Javascript.
- **`needsConfigModal`** (optional): boolean value defines that if the plugin needs an initial aditional configuration dialog. By default it is false, but if a true value is assigned, then it is neccesary to add the method ```getConfigTemplate``` to the plugin to define how the interfaz of this dialog would be. also, it will be the first that will be shown when the plugin is added.
- **`needsTextEdition`** (optional): boolean value used to specify if the plugin will need the provided tools for text edition. If false by default. It is assigned a true value, a new "hidden" property will appear in the state called "__text" that will contain plugin text. This is the only situation where a plugin can't have the method ```getRenderTemplate```, because in case it fails, it will automatically generate returning the value of __text.
- **`extraTextConfig`** (optional): this is a text chain separated by commas that specifies the concrete plugin activation of CKEditor for this plugin. An example of this would be that we would like to activate the plugin of CKEditor that will alow to change the size of the font and therefore create a plugin TextWithFontSizeSelectable. By default, it goes empty.
- **`needsXMLEdition`** (optional): boolean value that specifies if this plugin needs the XML management tools. By default it is false.
- **`allowFloatingBox`** (optional): boolean value that tells if the plugin can be added as a floating box to the course (without being inside a container). By default it is true.
- **`aspectRatioButtonConfig`** (optional) _DEPRECATED_: it is an object that is used to set up a button that blocks the aspect relation when changing the plugin size. It has two properties, one "location" that is an array where it is specified the keys of the different ancestors that a toolbar will have (tabs, accordion and subaccordion if existing), and another "defaultValue" that tells if it has to be active or not inicially (by default, not). This config will change its value to a boolean that will fix the localization(["main", "__sortable"]).
- **`aspectRatioButtonConfig`** (optional) _DEPRECATED_: it is an object that is used to config the button that blocks the aspect relation when changing the plugin size. It has two properties, a "location" one that is an array that is telling the keys of the different ancestors that will have in the toolbar(tabs, accordion and subaccordion if existing), and another "defaultValue" that tells if it has to be active or not initially (by default, not). This configuration changes to a boolean value that will set the localization (["main", "__sortable"]).
- **`needsPointerEvents`** (optional): boolean value that lets to manipulate the plugin with the mouse when editing, instead of only in visualization, easing its configuration (use example: center and zoom the map). By default it is false.
- **`limitToOneInstance`** (optional): boolean value that lets to limit to only one instance of the plugin per page.

Also in `getConfig()` intiial values width and height are specified. Slides can only have plugins with relative units(%) because it scales with screen size.
- **`initialWidth`**: Tells the initial width of the plugin in the documents. If not specified, default value is '20%'. It can be a percentage value, in pixels or 'auto'.
- **`initialHeight`**: Tells the initial height of the plugin in the documents. If not specified, default value is '20%'. It can be a percentage value, in pixels or 'auto'.
- **`initialWidthSlide`**: Tells the initial width of the plugin in the documents. If not specified, default value is `initialWidth`. It can be a percentage value, in pixels or 'auto'. It is mandatory if `initialWidth` is in px.
- **`initialHeightSlide`**: Tells the initial width of the plugin in the documents. If not specified, default value is `ìnitialHeight`. It can be a percentage value, in pixels or 'auto'. It is mandatory if `ìnitialHeight` is in px.


#### getToolbar
Here the buttons that we want to appear in the toolbar are set up. Basically it is compound by three parts: tabs, accordions and buttons (tabs are disabled right now because only one can exist).

```
getToolbar: function () {
  return {
    main: {
      __name: "Main",
      accordions: {
        basic: {
          __name: Dali.i18n.t('BasicVideo.Video'),
          icon: 'link',
          buttons: {
            url: {
              __name: Dali.i18n.t('BasicVideo.URL'),
              type: 'text',
              value: base.getState().url,
              autoManaged: false
            },
            controls: {
              __name: Dali.i18n.t('BasicVideo.Show_controls'),
              type: 'checkbox',
              checked: base.getState().controls,
              autoManaged: false
            },
            autoplay: {
              __name: Dali.i18n.t('BasicVideo.Autoplay'),
              type: 'checkbox',
              checked: base.getState().autoplay,
              autoManaged: false
            }
          }
        },
        style: {
          __name: Dali.i18n.t('BasicVideo.box_style'),
          icon: 'palette',
          buttons: {
            padding: {
              __name: Dali.i18n.t('BasicVideo.padding'),
              type: 'number',
              value: 0,
              min: 0,
              units: 'px',
              max: 100
            },
            borderStyle: {
              __name: Dali.i18n.t('BasicVideo.border_style'),
              type: 'select',
              value: 'solid',
              options: ['none', 'hidden', 'dotted', 'dashed', 'solid', 'double', 'groove', 'ridge', 'inset', 'outset', 'initial', 'inherit']
            },
            borderColor: {
              __name: Dali.i18n.t('BasicVideo.border_color'),
              type: 'color',
              value: '#000000'
            }
          }
        }
      }
    }
  };
}
```

As we can see, as in ```getConfig``` here an object with the whole structure is returnet. In the following section the structure will be explained and its descendants.
- This object will have as many properties as the tabs (as we said before that meanwhile only one can exist, "main" tab). Obviously, there can't be two tabs with the same name.
- Each tab will be at the same time an object with two properties, `__name` (that is a text chain that can have any desired value, even the ones got from translation files) and `accordions`, that is a dictionary with all the accordions that contains this tab.
- Cada uno de los acordeones tendrá una clave única por el que se le identificará y una serie de propiedades:
  - **`__name`**: nombre que se mostrará en la barra de herramientas.
  - **`icon`**: icono que se mostrará (se elegirá de la misma [lista](https://material.io/icons/)).
  - **`buttons`**: objeto con todos los botones que contendrá el acordeón.
  - **`accordions`**: objeto con los subacordeones que estarán contenidos. Serán iguales en forma excepto por el hecho de que no pueden contener subacordeones a su vez.
  - **`order`** (opcional): array que contiene las claves de los botones y subacordeones en el orden en el que se desea que se muestren en la barra de herramientas.
- Cada uno de los botones será también un objeto con las siguientes propiedades:
  - **`__name`**: nombre que se mostrará en la barra de herramientas.
  - **`type`**: determinará el tipo de control mostrado en la barra de herramientas. Uno de los siguientes:
    - **`color`**: Sobreescribe el input de color nativo de HTML para permitir la selección de colores con nivel de transparencia.
    - **`radio`**: Input radio. A elegir una de N opciones.
    - **`fancy_radio`**: Igual que input `*radio*` pero con iconos como botones en lugar de texto. Requiere algunos campos adicionales exclusivos de este plugin:
    - **`checkbox`**: Input checkbox. (Usa *`checked`* en lugar de *`value`*). 
    - **`vish_provider`**: Input de archivo desde VISH.
    - **`text`**: Input de texto.
    - **`number`**: Input numérico.
    - **`range`**: Input de rango (*`slider`*).
    - **`select`**: Input select. Precisa el campo *`options`* con un array de los valores entre los que elegir.
  - **`options`**: las opciones que va a mostrar. Es necesario para *`select`*, *`radio`* y *`fancy_radio`*.
  - **`tooltips`**: Texto a mostrar al pasar por encima de cada botón con el ratón. Exclusivo de *`fancy_radio`*.
  - **`icons`**: Nombre Material icon para cada opción (ej. 'warning'). Exclusivo de *`fancy_radio`*. Se elegirá de la [lista](https://material.io/icons/) de material icons. Se especifica en forma de array de strings en el mismo orden que las `options`.
  - **`value`**: el valor que va a tener. En caso de ser de tipo "checkbox", en vez de **`value`**, será **`checked`**.
  - **`units`**: las unidades que va a tener, si es que tiene sentido (por ejemplo, "px" o "%" para un `number` o un `range`).
  - **`min`**: valor mínimo que puede tener, si es que tiene sentido (por ejemplo, para un `number` o un `range`).
  - **`max`**: valor máximo que puede tener, si es que tiene sentido (por ejemplo, para un `number` o un `range`).
  - **`step`**: cambio mínimo, si es que tiene sentido (por ejemplo, para un `number` o un `range`).
  - **`autoManaged`**: valor booleano que indica si la actualización del valor es automática o no. En caso de no serlo, cuando cambie el valor se llamará al método ´handleToolbar(name, value)´ pasando como parámetros la clave del botón y el nuevo valor. Por defecto es verdadero.

#### getInitialState
Aquí se define el estado que se quiera que tenga el plugin. DALI se encarga de mantener los valores de cada instancia 
```
getInitialState: function () {
  return {
    url: 'http://nemanjakovacevic.net/wp-content/uploads/2013/07/placeholder.png'
  };
}
```

#### handleToolbar(name, value)
Como ya se ha dicho antes, cuando se declara que el botón no es **`autoManaged`** y cambia su valor, este método es invocado recibiendo como parámetros la clave del botón y el nuevo valor. Lo habitual es usarlo para cambiar valores del estado.
```
handleToolbar: function (name, value) {
  base.setState(name, value);
}
```

#### getRenderTemplate(state)
Esta es, junto con **`getConfig`** la otra única función obligatoria (excepto si se configura para que necesite texto, que la genera automáticamente si no existiera).
El objetivo de este método es devolver una cadena de texto puede hacerse o bien concatenándolas o bien generando los elementos usando _document.createElement()_, asignándole los valores y devolviendo `innerHTML` (suponiendo que el **flavor** seleccionado sea "plain"). Siempre se debe devolver un único elemento raíz y no debe ser una etiqueta con autocierre.
```
**INCORRECTO**
<img />
<span></span>

**INCORRECTO**
<img />

**CORRECTO**
<div>
  <img />
  <span></span>
</div>
```
En función del estado del plugin (recibido como parámetro), se puede devolver una interfaz u otra.
```
getRenderTemplate: function (state) {
  return "<video " + 
    ((state.controls === "checked") ? " controls " : "") + 
    ((state.autoplay === "checked") ? " autoplay " : "") + 
    " style=\"width: 100%; height: 100%; pointer-events: 'none'; z-index:0;\" src=\"" + 
    state.url + "\" class=\"basicImageClass\"></video>";
}
```

#### getConfigTemplate(state)
Su funcionamiento es el mismo que el de **`getRenderTemplate`**, solo que la interfaz que genera es para el diálogo de configuración del plugin.

#### afterRender(element, state)
Se utiliza cuando se quiere volver a pintar la interfaz después de que se haya renderizado el plugin por primera vez. Un ejemplo de ello es querer reposicionar elementos en función del tamaño con el que se han generado (si se intentara antes, no habría acceso al elemento físico del DOM). Recibe como parámetros el propio elemento extraído del DOM y el estado del plugin.

#### pointerEventsCallback(state)

Se llama esta función al activar/desactivar los pointerEvents en los plugins que lo permitan. Tiene dos parámetros:
* *`bool`*: `true` si están activados los eventos del ratón y `false` si no lo están.
* *`toolbarState`*: Estado actual del plugin.

```javascript
pointerEventsCallback: function(bool, toolbarState) {
    // Muestra los controles manuales solo cuando pointer events está activado
    base.setState('showControls', bool);
}
```


#### funciones auxiliares(event, element, parent)
Se pueden definir cuantas funciones auxiliares se desee. Si además, se desean utilizar como controladores de eventos de la plantilla de renderizado, entonces recibirán automáticamente el evento lanzado, el elemento que lo disparó y la plantilla completa del plugin. Para que esto funcione correctamente, debe incluirse anteponiendo el prefijo `$dali$.` al nombre de la función, incluyendo los paréntesis para invocarla, y sin parámetros (serán ignorados).
```
getRenderTemplate: function(state){
  return "<div><img onClick=\"$dali$.showDiv()\" /></div>";
},
showDiv: function(event, element, parent){
  alert("Hola");
}
```
En este caso, "event" contendría el evento de click con toda la información pertinente, "element" el elemento ```<img>``` extraído del DOM y "parent" el ```<div>```. Un caso de uso es que al hacer click en una parte de la plantilla, por ejemplo, en una caja desplegable, se quiera ocultar o mostrar. En este caso, si localizamos la caja que hemos de desplegar mediante el identificador, debemos hacer uso del "parent" como contexto para limitar la búsqueda, o en caso contrario puede no encontrar el que se esperaba.
```
$( "div[id^='bloque']", parent).slideUp( "fast", function() {});
```

### Contenedores de plugins
Si en cualquier momento se desea que un plugin pueda alojar a otros plugins, lo único que hay que hacer es añadir en la plantilla una etiqueta de `<plugin />`. Esta etiqueta debe estar contenida en un elemento y ser su único descendiente (la forma más sencilla de hacer esto es crear un `<div>` que tenga las propiedades deseadas (color, tamaño, etc.) y hacer que contenga la etiqueta `<plugin />`). 

Además, el `<plugin />` debe tener un atributo llamado _`plugin-data-key`_ que tendrá como valor una clave única dentro del conjunto de `<plugin />`s que contenga la plantilla, para poder ser identificado correctamente y asignarle su contenido. Si se definiera también una plantilla para el visor, las claves han de ser iguales para poder mostrar el contenido creado en el editor.

A continuación se listarán el resto de atributos que pueden definirse para configurar un contenedor de plugins:
- _`plugin-data-resizable`_: si se incluye este atributo (no hace falta darle un valor), entonces se activará el redimensionado del mismo.
- _`plugin-data-initialHeight`_: el valor de este atributo indica el tamaño inicial que se desea que tenga el contenedor de plugins. Puede darse en cualquier unidad, ya sea relativa o absoluta. La forma de determinar el tamaño de los contenedores se realiza del siguiente modo:
 - Si tiene el atributo _`plugin-data-height`"_, se usa su valor. En caso de no tenerlo, se crea y se le da el valor calculado a continuación.
 - Si tiene definido el atributo _`plugin-data-initialHeight`_, se usa su valor. Si no, continúa.
 - Si tiene definido el atributo _`plugin-data-resizable`_, se le da el valor 150 (píxeles). Si no, se le asigna el total de la altura del padre (100%). Tras esto, la altura queda guardada en _"`plugin-data-height`"_ y posteriormente en el estado del plugin.
- _`plugin-data-default`_: el valor de este atributo es una lista de nombres de plu`package.json`gins separados por espacios que se quiera añadir al contenedor según se cree.
- _`plugin-data-display-name`_: es el valor que se utiliza en la barra de herramientas para identificar a este contenedor en concreto y poder configurarlo. Si no se asigna ninguno, toma por defecto el valor "Contenedor" y un número.

### Creación del plugin para el visor
La creación del plugin para el visor no requiere de conocimientos adicionales a los ya vistos, si bien es cierto que las funciones auxiliares toman más relevancia aquí ya que es donde se pueden usar (en el modo edición no se puede interactuar con el interior de los plugins). Sin embargo, como no es obligatorio que un plugin tenga desarrollados ambos modos (por ejemplo, en una imagen no tiene sentido), se permite la inclusión de funciones auxiliares por si se quisiera algún tipo de interacción en la visualización (que abriera un enlace web, por poner un caso).

### Estructura de dependencias del plugin
Las dependencias de un módulo de node habitualmente se definen en un [package.json](https://docs.npmjs.com/files/package.json). Este es un archivo en formato JSON que incluye la versión, el nombre, elementos de configuración y las dependencias entre otras cosas.

```
{
    "name": "nombre del plugin", 	        //(campo obligatorio)
    "version" : "version del plugin", 	//(campo obligatorio)
    "dependencies": {
        "nombre de dependencia de npm": "versión del paquete",
    },
    config:{
        "localDependencies":{
            "nombre": "ruta a la librería"
        },
        "aliases": {
            "nombre de la dependencia": "nombre para exportar"
        },
        "css": {
            "nombre" : "ruta al archivo css"
        }
    }
}
```

En un plugin de Dali Editor se permiten tres tipos de dependencias:
- **Dependencia de npm**: se pueden obtener los repositorios de [npm](https://www.npmjs.com), habitualmente son públicas pero pueden ser privadas, son librerías javascript empaquetadas dentro de un repositorio de npm. Dentro del package.json deben estar en el apartado dependencies. Si quiere utilizarse un nombre global para la dependencia utilizada debe utilizarse -> config -> aliases.

- **Dependencia local**: para inyectar directamente una librería de javascript dentro de la aplicación se deben usar las dependencias locales. Dentro del JSON deben estar dentro de -> config -> dependencies.

- **Dependencia de estilos**: son hojas de estilos css. Dentro del JSON deben estar dentro de -> config -> css.