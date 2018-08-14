Los plugins enriquecidos son aquellos que son capaces de interactuar con el resto de la aplicación, en lugar de estar restringidos únicamente al área del plugin.
En concreto, los plugins enriquecidos contienen "hotspots" que permiten navegar entre las distintas secciones de un documento o incluso lanzar vistas emergentes (vistas contenidas).
Los objetos que permiten enlazar estos plugins con distinto contenido se llaman marcas. Las marcas son pequeños iconos que aparecen en el plugin y conducen a un contenido distinto cuando el usuario hace click. Depende del tipo de plugin, las marcas toman distintos valores (píxeles x,y para imagenes, coordenadas para mapa, porcentaje para vídeo, etc.)
A continuación se expondrán los campos adicionales que precisan los plugins enriquecidos respecto de los normales.

### Campos adicionales de configuración:
#### `getConfig`

Por supuesto, para que un plugin sea enriquecido, lo primero que hay que hacer es marcar como `true` el campo `isRich`.
Además es necesario configurar el campo `marksType` como se explica a continuación.

* **`isRich`**: `true` para hacer que un plugin sea enriquecido.
* **`marksType`**: Un array con un único objeto javascript con las siguientes propiedades:
    * **`name`**: Nombre del tipo de marca. Por ejempo 'Coordenadas', 'Posición', 'Momento', etc.
    * **`format`**: Pista para el usuario de cual debe ser el formato de la marca. Por ejemplo:  '[Lat,Lng]',
    * **`default`**: Valor por defecto de la marca. Por ejemplo: '40.452,-3.727' para coordenadas.
    * **`defaultColor`**: Color por defecto del icono de la marca. Por ejemplo: '#222222',

Ejemplo:

```javascript
{
    name: 'HotspotImages',
    displayName: 'Imagen enriquecida',
    category: 'image',
    needsConfigModal: false,
    flavor: "react",
    needsTextEdition: false,
    icon: 'image',
    initialWidth: '25%',
    isRich: true,
    marksType: [{ name: 'Posición', key: 'value', format: '[x,y]', default: '0,0', defaultColor: '#222222' }],
}
```



### Funciones adicionales:

#### `parseRichMarkInput(x, y, width, height, toolbarState, boxId)`

Esta función debe convertir las coordenadas del punto que se clicó al crear la marca, en el valor que queremos que tome la marca.

Disponemos del parámetro `value``, que es un array con los siguientes atributos:

* `x`: Número de px desde el extremo izquierdo de la zona de creación de marcas.
* `y`: Número de px desde el extremo superior de la zona de creación de marcas.
* `width`: Ancho en px de la zona de creación de marcas.
* `height`: Alto en px de la zona de creación de marcas.
* `toolbarState`: Estado de la instancia del plugin en el momento de creación de la marca.
* `boxId`: Identificador de la caja de la instancia del plugin.

El icono que representa una marca <img src="https://image.flaticon.com/icons/png/512/33/33622.png" width="20" height="20" /> tiene 24px de ancho y 26px de alto,
por lo que si queremos posicionarlo desde su pico inferior, debemos sumarle 12 a `x`, y 26 a `y`.

Debemos devolver el valor de la ubicación en el formato que hemos especificado en el campo  `marksType`:


Ejemplo:

```javascript
 parseRichMarkInput: function(x, y, width, height, toolbarState, boxId) {
    // Devuelve el valor en porcentaje de la ubicación de la marca
    let xx = (x + 12) * 100 / width;
    let yy = (y + 26) * 100 / height;
    let finalValue = yy.toFixed(2) + "," + xx.toFixed(2);
    return finalValue;
}
```

#### `validateValueInput(value)`

Cuando se introduce el valor de la marca directamente (a través del modal), es necesario comprobar que sea un valor correcto.
El parámetro `value` contiene el valor introducido por el usuario. Tras comprobar si es válido podemos devolver un objeto con los siguientes atributos:
* *`isWrong`*: Boolean que vale `true` si el valor es incorrecto y `false` si es correcto.
* *`value`*: El valor definitivo que se almacenará en la marca. Sólo es necesario cuando el valor es correcto. Puede ser el original o se puede alterar (redondear, por ejemplo).
* *`message`*: El mensaje de error que se le muestra al usuario. Sólo es necesario cuando el valor es incorrecto.

```javascript
validateValueInput: function(value) {
    let regex = /(^-*\d+(?:\.\d*)?),(-*\d+(?:\.\d*)?$)/g;
    let match = regex.exec(value);
    if(match && match.length === 3) {
        let x = Math.round(parseFloat(match[1]) * 100) / 100;
        let y = Math.round(parseFloat(match[2]) * 100) / 100;
        if (isNaN(x) || isNaN(y)) {
            return { isWrong: true, message: "Debes introducir valores numéricos" };
        }
        value = x + ',' + y;
    } else {
        return { isWrong: true, message: "Debes intrudocir valores con el formato x,y" };
    }
    return { isWrong: false, value: value };
}
```


### Mostrando las marcas en el plugin

#### `getRenderTemplate`

Es responsabilidad del creador de plugins el mostrar las marcas en el componente. Esto se realizará desde `getRenderTemplate`.
Las marcas se almacenan en el estado de la siguiente manera:
```javascript
state: {
    ...,
    marksById: {
       rm-1234567890123 : {
           color: "#000001",
           connectMode: "existing",
           connection: "cv-1534265515225",
           displayMode: "navigate",
           id: "rm-1534265515225",
           origin: "bo-1534265510748",
           title: "Nueva marca 1",
           value: "51.33,58.24"

       }
    }
}
```
Por lo que tendremos que utilizar esa información para renderizar las marcas en el HTML de nuestro plugin.
A continuación se muestra un ejemplo de un plugin de imagen con marcas hecho en React.

```javascript
getRenderTemplate: function(state) {
    let marks = state.__marks;
    let Mark = ({ idKey, title, style, color }) => (
        <MarkEditor style={style} time={1.5} mark={idKey} base={base}>
            <OverlayTrigger key={idKey} text={title} placement="top" overlay={<Tooltip id={idKey}>{title}</Tooltip>}>
                <a className="mapMarker" href="#">
                    <i key="i" style={{ color: color }} className="material-icons">room</i>
                </a>
            </OverlayTrigger>
        </MarkEditor>);

    let markElements = Object.keys(marks).map((id) =>{
        let value = marks[id].value;
        let title = marks[id].title;
        let color = marks[id].color;

        let position;
        if (value && value.split(',').length === 2) {
            position = value.split(',');
        } else{
            position = [0, 0];
        }

        return (<Mark key={id} style={{ position: 'absolute', top: position[0] + "%", left: position[1] + "%" }} color={color} idKey={id} title={title} />);
    });

    return (
        <div className="dropableRichZone">
            <img className="basicImageClass" style={{ height: "100%", width: "100%" }} src={state.url}/>
            {markElements}
        </div>
    );
    }
```

Como se ve en el ejemplo, hay que tener en cuenta varios puntos importantes:
* La zona de creación de marcas debe estar marcada con la clase `dropableRichZone`
* Debemos parsear el valor de las marcas para obtener, en este caso, las coordenadas ***x*** e ***y*** por separado.
* Como se ha mencionado antes, al posicionar las marcas tenemos que tener en cuenta el offset de *12px* horizontal y *24px* vertical del cursor.
* Por facilidad, se puede emplear el componente ``*Mark*`` para renderizar el icono de la marca.
* Además, en la interfaz del modo de edición, es necesario envolver la marca en el componente `MarkEditor` para poder editar las marcas arrastrándolas.
* Se debe especificar también una plantilla para el **visor** en la que se muestren las marcas sin el envoltorio de `MarkEditor`.

### Avanzado: Creación de marcas

La API de plugins gestiona internamente la creación de marcas, por lo que si estás desarrollando un plugin no debes preocuparte por eso.
Si por el contrario quieres contribuir al desarrollo del editor en general, puede que te interese saber como se gestionan las marcas dentro del estado del plugin.
En la `toolbar` de la `EditorBox` de un plugin enriquecido se añade el objeto `__marks`, que contiene todas las marcas de dicha `EditorBox`. Un ejemplo de `__marks` es el siguiente:

```javascript
marksById: {
    rm-1503586125233: {
        color: "#000001",
        connectMode: "existing",
        connection: "cv-1534265515225",
        displayMode: "navigate",
        id: "rm-1534265515225",
        origin: "bo-1534265510748",
        title: "Nueva marca 1",
        value: "51.33,58.24"
    }
}
```

A continuacion se explicará el significado de cada propiedad:
* **`color`**: El color que tendrá la marca, en formato hexadecimal.
* **`connectMode`**: El tipo de enlace de la marca. En principio existen 3:
    * **`new`**: Enlaza a una vista contenida nueva, que se crea a la vez que la marca.  Ejemplo: `cv-14892323234342`.
    * **`existing`**: Enlaza a una vista o vista contenida existente. Ejemplo: `pa-3232323234342`.
    * **`url`**: Enlaza a una URL externa. Ejemplo: 'https://github.com'
    * **`popup`**: Lanza un mensaje de PopUp.
* **`connection`**: El destino de la marca. Puede ser una vista contenida, una vista normal o una URL externa.
* **`displayMode`**: Uso futuro. Por ahora siempre toma el valor `"navigate"`.
* **`id`**: Identificador único de la marca, debe coincidir con la key que se le proporciona en el objecto `marksById`
* **`title`**: Título de la marca.
* **`value`**: Valor de la marca.

Tienes acceso a todas estas propiedades desde el fichero de definición del plugin, por lo que puedes usarlas para influir en la forma en la que se muestran las marcas.