## Sistema básico
El fichero ```common/themes/definitions/<NombreDelTena>/<NombreDelTema>.js``` es el fichero principal de definición del tema. En él se definen sus variables principales, tales como la paleta de colores o la fuente empleadas. Se trata de un diccionario con la siguiente estructura:

```javascript
export const DEFINITION = {
    viewName: ['English title', 'Spanish title'],
    font: 'Ubuntu',
    background: {
       f16_9: [
            '#ffffff',
            'url(/themes/orange/background_images/back169.jpg)',
        ],
        f4_3: [
            '#ffffff',
            'url(/themes/orange/background_images/back43.jpg)',
        ],
    },
    colors: {
        themeColor1: '#17CFC8',
        themeColor2: '#ff444d',
        themeColor3: '#4bff9f',
        themeColor4: '#65caff',
        themeColor5: '#ffbe45',
        themeColor6: '#1d1d1d',
        themeColor7: '#1d1d1d',
    },
    images: {
        template1: { left: 'left.jpg' },
        template3: { topLeft: 'forest.jpg', topRight: 'jungle.jpg', bottomLeft: 'desert.jpg', bottomRight: 'meadow.jpg' },
        template7: { left: 'placeholder.svg' },
    },
};

```

A continuación se detallan algunos de los parámetros del diccionario:
- **`viewName`**: array que contiene el nombre del tema en español (primera posición) y en inglés (segunda posición).
### font
Fuente utilizada por el tema. Ha de estar disponible en [Google Fonts](https://fonts.google.com). 
### background
Define los colores e imágenes de fondo disponibles en el tema. Se difenrencian en dos grupos según la relación de aspecto del recurso (4:3 ó 16:9). De esta forma pueden elegirse imágenes distintas para cada caso. La imágenes escogidas deberán ubicarse en el directorio ```dist/themes/<NombreDelTema>/background_images/```
### colors
- **`colors`** (opcional): especifica el icono que aparecerá junto al nombre del plugin, debe seleccionarse de esta lista [iconos](https://material.io/icons/). En caso de que iconFromUrl (a continuación) sea ```true```, podrá utilizarse cualquier imagen desde una url en vez de un icono de la lista anterior.
### images
- **`images`** (opcional): es un valor booleano que permite utilizar imágenes en vez de iconos en el apartado icon. Por defecto, es ```false```.
### templates
- **`templates`** (opcional): es un valor booleano que da acceso a las funcionalidades de plugins enriquecidos. Por defecto, es falso.

## Sistema avanzado
Adicionalmente se dispone de un fichero SCSS en el que es posible definir nuevas reglas de estilo para el tema creado, mediante asignación de clases. Puedes encontrar dicho fichero en ```common/themes/scss-files/<NombreDelTena>/<NombreDelTema>.scss```. Para el tema por defecto de EDiphy el fichero es: 
```scss
.default {
  font-family: var(--themePrimaryFont, 'Ubuntu');

  .title {
    display: block;
    background-color: transparent;

    .cab {
      font-size: 2em;
      padding: 1em;
      .cabtabla_numero{
        padding: 0.2em 0.3em;
        line-height: 1em;
        color: var(--themeColor1);
        font-family: var(--themePrimaryFont, 'Ubuntu');
      }
      .editCourseTitle{
        font-size: 1em;
        height: auto;
        border-radius: 0;
        border-color: var(--themeColor1);
      }
      .editNavTitle{
        font-size: 0.8em;
        height: auto;
        border-radius: 0;
        border-color: var(--themeColor1);
      }.editNavSubTitle{
         font-size: 0.6em;
         height: auto;
         border-radius: 0;
         color: var(--themeColor1);
       }

      h1{
        margin: 0.1em;
        font-size: 1em;
        color: var(--themeColor1);
      }
      h2{
        margin: 0.4em;
        font-size: 0.8em;
        color: var(--themeColor1);
      }
      h3{
        margin: 0.4em;
        font-size: 0.7em;
        color: var(--themeColor3);
      }
      h4{
        margin: 0.4em;
        font-size: 0.6em;
        color: var(--themeColor4);
      }
      .breadcrumb a{
        margin: 0.4em;
      }
      .infoIcon {
        cursor: help;
        font-size: 0.9em;
        color: #555;
        vertical-align: top;
        position: absolute;
        top: 0.7em;
        right: 0.7em;
      }
    }
  }
}
```

Para que el tema creado se aplique correctamente es obligatorio que la clase principal del fichero tenga el mismo nombre del tema ```.nombreDelTema```. La estructura deseada se crea por defecto al utilizar la herramienta CLI. 

En el fichero se emplean como variables personalizables CSS los colores definidos en el campo ```colors``` del sistema básico. De esta forma es posible asignar determinados colores a cada elemento. 

**Importante:** todas las reglas de estilo deberán tener unidades relativas ```em```. De lo contrario el sistema de temas transformara las unidades en ```px``` a ```em```tomando como tamaño base ```14px```.