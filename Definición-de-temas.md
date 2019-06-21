## Sistema básico
El fichero ```common/themes/definitions/<NombreDelTena>/<NombreDelTema>.js``` es el fichero principal de definición del tema. En él se definen las variables principales del tema, tales como la paleta de colores o la fuente empleadas. Se trata de un diccionario con la siguiente estructura:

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

A continuación se detallan los parámetros del diccionario:
- **`viewName`**: array que contiene el nombre del tema en español (primera posición) y en inglés (segunda posición).
- **`font`**: fuente utilizada por el tema. Ha de estar disponible en [Google Fonts](https://fonts.google.com). 
- **`background`**: define los colores e imágenes de fondo disponibles en el tema. Se difenrencian en dos grupos según la relación de aspecto del recurso (4:3 ó 16:9). De esta forma pueden elegirse imágenes distintas para cada caso. La imágenes escogidas deberán ubicarse en el directorio ```dist/themes/<NombreDelTema>/background_images/```
- **`colors`** (opcional): especifica el icono que aparecerá junto al nombre del plugin, debe seleccionarse de esta lista [iconos](https://material.io/icons/). En caso de que iconFromUrl (a continuación) sea ```true```, podrá utilizarse cualquier imagen desde una url en vez de un icono de la lista anterior.
- **`images`** (opcional): es un valor booleano que permite utilizar imágenes en vez de iconos en el apartado icon. Por defecto, es ```false```.
- **`templates`** (opcional): es un valor booleano que da acceso a las funcionalidades de plugins enriquecidos. Por defecto, es falso.

## Sistema avanzado
Adicionalmente se dispone de un fichero SCSS en el que es posible definir nuevas reglas de estilo para el tema creado, mediante asignación de clases. Puedes encontrar dicho fichero en ```common/themes/scss-files/<NombreDelTena>/<NombreDelTema>.scss```

**Importante:** todas las reglas de estilo deberán tener unidades relativas ```em```. De lo contrario el sistema de temas transformara las unidades en ```px``` a ```em```tomando como tamaño base ```14px```.