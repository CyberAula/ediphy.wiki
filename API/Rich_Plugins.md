## Plugins Enriquecidos

Rich Plugins are the ones that are able to to interact with the rest of the application, instead of being restricted only to a plugin area. Concretely, enriched plugins have "hotspots" that allow to navigate between different sections of a course or even to through emerging views (contained views). Objects allow to link these plugins with different content are called marks. Marks are small icons that appear in the plugin and drive to a certain content when the use does click. Depending on the kind of plugin, marks take different values (pixels x,y for images, coordinates fora  map, and time for the video, etc.)
Some additional fields would be exposed that precise enriched plugins from normals.

### Aditional configuration fields:
#### `getConfig`

Of course, for a plugin to be Rich, first of all that has to be done is to flag `true` in `isRich` field.
Also it is neccesary to config the `marksType` field as in the following explanation.

* **`isRich`**: `true` to make the plugin Rich
* **`marksType`**: An array with an only javascript object with the following properties:
    * **`name`**: Name for this kind of mark. i.e. 'Coordinates', 'Position', 'Moment', etc.
    * **`format`**: Tip for the user to know which is the mark format. i.e. '[Lat,Lng]',
    * **`default`**: Default value of the mark. i.e. '40.452,-3.727' for coordinates.
    * **`defaultColor`**: Default color for mark icon. i.e.: '#222222',
    
Example:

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

    

### Additional functions:

#### `parseRichMarkInput(...value)`
 
This function must convert point coordinates that was clicked when creating the mark, in the value that we wnats the mark to take.

We have the parameter `value`` available that is an array with the following attributes:
* `value[0]`: Number of pixels from the left edge to the creation marks zone.
* `value[1]`: Number of pixels from the top edge of the creation marks zone.
* `value[2]`: Width pixels of the mark creation zone.
* `value[3]`: Width pixels of the mark creation zone.

The icon represents a mark <img src="https://image.flaticon.com/icons/png/512/33/33622.png" width="20" height="20" /> has 24px width and 26px height, 
so in case we want to position it from its bottom edge, we should sum 12 to value[0], and 26 to value[1].

We should return the location value in the specified format in the field `marksType`:


Example:

```javascript
 parseRichMarkInput: function(...value) {
    // Devuelve el valor en porcentaje de la ubicación de la marca
    let x = (value[0] + 12) * 100 / value[2];
    let y = (value [1] + 26) * 100 / value[3];
    let finalValue = y.toFixed(2) + "," + x.toFixed(2);
    return finalValue;
}
```

#### `validateValueInput(value)`

When a value of a mark is directly input (through the modal), it is neccesary to check that is a correct value.
The `value` parameter contains the input value by the user. To check if this is valid we can return an object with the following attributes:
`value` parameter contains the user input. After checking if it is valid we can return an object with the following attributes:
* *`isWrong`*: Boolean that is `true` if the value is incorrect and `false` if correct
* *`value`*: Definitive value that the mark will store. It is only neccesary when the value is correct. Can be the original or can be altered(rounding, as example)
* *`message`*: Error message that is shown to the user. Only neccesary when value is incorrect.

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


### Showing plugin marks

#### `getRenderTemplate`

It is the creator responsability for the plugin to show components mark. This will happen from `getRenderTemplate`.
The marks are stored in the state the following way:

```javascript
state: {
    ...,
    __marks: {
       rm-1234567890123 : {
           color:"#222222",
           connectMode: "new",
           connection: "cv-1503518431061",
           displayMode: "navigate",
           id: "rm-1503518431061",
           title: "Nueva marca 1",
           value: "49.74,53.75"
       }     
    }
}
```
Therefore we should use these all information to render HTML marks for our plugin. Now an image plugin with marks is shown as an example made in React.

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

As seen in the example, there are several points to know:
* Creation mark zone should marked by the class `dropableRichZone`
* We should parse the value of the marks to obtain, in this case, the coordinates ***x*** and ***y*** separately
* As said before, when setting the mark position we should realize the offset of *12px* horizontal and *24px* vertical of the cursor.
* It is neccesary to wrap the mark in the component `MarkEditor` to be able to edit the marks dragging them.
* It also should be specified in a **visor** template where the marks are shown withouth the wrap of `MarkEditor`.

### Advanced: Mark Creation

The plugins API manages internally the marks creation, in case you are developing the plugin you shouldn't care about it.
On the contrary if you want to contribute to the general editor development, it can be interesting to know how these marks are managed inside the plugin state.
In the `toolbar` of the `EditorBox` of a Rich Plugin `__marks` object is added, and contain all the marks from that `EditorBox`. In example of `__marks` is the following: siguiente:

```javascript
__marks: {
    rm-1503586125233: {
        color: "#222222",
        connectMode: "new",
        connection: "cv-1503586125233",
        displayMode: "navigate",
        id: "rm-1503586125233",
        title: "Nueva marca 1",
        value: "0,0"
    }
}
```

Here it is explained the meaning of every property:
* **`color`**: Mark color in hex format.
* **`connectMode`**: Kind of link for the mark. Mainly 3:
    * **`new`**: Links to a new contained view, that is created at the same time as the mark. Example: `cv-14892323234342`.
    * **`existing`**: Links to an existant view or contained view. Example:`pa-3232323234342`.
    * **`url`**: Link to an external URL. Example: 'https://github.com'.
* **`connection`**: The mark destination. Can be a contained view, a new view or an external URL.
* **`displayMode`**: For now, always take the `"navigate"` value.
* **`id`**: Unique mark identifier, should be the same as the key provided in the object `__marks`.
* **`title`**: Mark title.
* **`value`**: Mark value.

You have access to all these properties from the definition plugin file, so you can use them to influence the form that marks are shown.