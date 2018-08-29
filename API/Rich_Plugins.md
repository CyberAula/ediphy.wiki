Rich Plugins are the ones that are able to to interact with the rest of the application, instead of being restricted only to the plugin area.
Specifically, rich plugins have "hotspots" that allow to navigate between different sections of a course or even trigger emerging views (contained views).
The objects allow to link these plugins with different content are called marks.
Marks are small icons that appear in the plugin which transport the user to a certain content when he/she clicks on them.
Depending on the kind of plugin, marks take different values (pixels x,y for images, coordinates for a map, percentage for the video, etc.)
The necesary attributes for defining a rich plugin are explained below:
### Aditional configuration fields:
#### `getConfig`

Of course, for a plugin to be rich, first of all that has to be done is to flag `true` in `isRich` field.
Also, it is neccesary to configure the `marksType` field as in the following explanation.

* **`isRich`**: `true` to make the plugin Rich
* **`marksType`**: A javascript object with the following properties:
    * **`name`**: Name for this kind of mark. i.e. 'Coordinates', 'Position', 'Moment', etc.
    * **`format`**: Tip for the user to know which is the mark format. i.e. '[Lat,Lng]',
    * **`default`**: Default value of the mark. i.e. '40.452,-3.727' for coordinates.
    * **`defaultColor`**: Default color for mark icon. i.e.: '#222222',
    
Example:

```javascript
{
    name: 'HotspotImages',
    displayName: 'Rich Image',
    category: 'image',
    needsConfigModal: false,
    flavor: "react",
    needsTextEdition: false,
    icon: 'image',
    initialWidth: '25%',
    isRich: true,
    marksType: { name: 'Position', key: 'value', format: '[x,y]', default: '0,0', defaultColor: '#222222' },
}
```

    

### Additional functions:

#### `parseRichMarkInput(x, y, width, height, toolbarState, boxId)`
 
This function must convert point coordinates of the position where the mark was dropped on creation to the value that we want the mark to take for each specific plugin.
The function receives as an argument the following values
We have the parameter `value`` available that is an array with the following attributes:
* `x`: Number of pixels from the left edge to the creation marks zone.
* `y`: Number of pixels from the top edge of the creation marks zone.
* `width`: Width pixels of the mark creation zone.
* `height`: Width pixels of the mark creation zone.
* `toolbarState`: State of the plugin instance in the moment when the mark is created
* `boxId`: Box id for the plugin instance.

The icon represents a mark <img src="https://image.flaticon.com/icons/png/512/33/33622.png" width="20" height="20" /> has 24px width and 26px height, 
so in case we want to position it from its bottom edge, we should sum 12 to value[0], and 26 to value[1].

We should return the location value in the specified format in the field `marksType`:


Example:

```javascript
 parseRichMarkInput: function(x, y, width, height, toolbarState, boxId) {
    // Devuelve el valor en porcentaje de la ubicación de la marca
    let xx = (x + 12) * 100 / width;
    let yy = (y + 26) * 100 / height;
    let finalValue = xx.toFixed(2) + "," + yy.toFixed(2);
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
            return { isWrong: true, message: "Not a number" };
        }
        value = x + ',' + y;
    } else {
        return { isWrong: true, message: "Must have the format: x,y" };
    }
    return { isWrong: false, value: value };
}
```


### Showing plugin marks

#### `getRenderTemplate(state, props)`

It is the creator responsability for the plugin to show components mark. This will happen from `getRenderTemplate`.
The marks are stored in the state the following way:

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
           title: "New mark 1",
           value: "51.33,58.24"

       }
    }
}
```
Therefore we should use all this information to render the marks in our plugin's interface.
Below an image plugin with marks is shown as an example made in React.

```javascript
getRenderTemplate: function(state, props) {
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
    
        return (<Mark key={id} style={{ position: 'absolute', top: position[1] + "%", left: position[0] + "%" }} color={color} idKey={id} title={title} />);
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
* It is recommended to use the *`Mark`* component for rendering the marks.
* Also, it is neccesary to wrap the mark in the component `MarkEditor` to be able to edit the marks dragging them.
* A viewer template must also be specified, where the marks are shown without the wrap of `MarkEditor`.

### Advanced: Mark Creation

The plugin API manages internally the marks creation, in case you are developing the plugin you shouldn't care about it.
On the contrary if you want to contribute to the general editor development, it can be interesting to know how these marks are managed inside the plugin state.
In the `toolbar` of the `EditorBox` of a Rich Plugin `__marks` object is added, and contain all the marks from that `EditorBox`. In example of `__marks` is the following: siguiente:

```javascript
marksById: {
    rm-1503586125233: {
        color: "#000001",
        connectMode: "existing",
        connection: "cv-1534265515225",
        displayMode: "navigate",
        id: "rm-1534265515225",
        origin: "bo-1534265510748",
        title: "New mark 1",
        value: "51.33,58.24"
    }
}
```

All properties are explained below:

* **`color`**: Mark color in hex format.
* **`connectMode`**: Kind of link for the mark. Mainly 3:
    * **`new`**: Links to a new contained view, that is created at the same time as the mark. Example: `cv-14892323234342`.
    * **`existing`**: Links to an existant view or contained view. Example:`pa-3232323234342`.
    * **`url`**: Link to an external URL. Example: 'https://github.com'.
    * **`popup`**: Triggers a popup message.
* **`connection`**: The mark destination. Can be a contained view, a new view or an external URL.
* **`displayMode`**: For now, always take the `"navigate"` value.
* **`id`**: Unique mark identifier, should be the same as the key provided in the object `__marks`.
* **`title`**: Mark title.
* **`value`**: Mark value.

You have access to all these properties from the definition plugin file, so you can use them to influence the form that marks are shown.