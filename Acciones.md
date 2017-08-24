

Como ya se ha visto antes, las acciones son simples objetos que tienen un identificador único y pueden contener una propiedad que actúa como carga ("payload") .
Ejemplo: **` {type: ADD_BOX, payload: {ids, type,  draggable, resizable, content, toolbar, config, state, initialParams}}`**
En la siguiente tabla se muestra el resumen de acciones:

|Tipo|Payload|Función|Descripción|
|---  |--- |--- |---  |
|ADD_BOX| `{ids, draggable, resizable, content, toolbar, config, state, initialParams}`  | addBox | Añade un `DaliBox`.|
|ADD_NAV_ITEM| `{ id, name, parent, type, position, hasContent }` | addNavItem | Añade una vista.|
|ADD_RICH_MARK| `{ parent, mark, state }` | addRichMark | Añade una marca.|
|CHANGE_COLS| `{id, parent, distribution, boxesAffected}` | changeCols | Cambia la distribución de columnas en un `SortableContainer`.|
|CHANGE_CONTAINED_VIEW_NAME| `{id, title}` | changeContainedViewName | Renombra una vista contenida.|
|CHANGE_GLOBAL_CONFIG| `{prop, value}` | changeGlobalConfig | Edita la configuración global.|
|CHANGE_NAV_ITEM_NAME| `{id, title}` | changeNavItemName | Renombra una vista.|
|CHANGE_ROWS| `{id, parent, column, distribution, boxesAffected}`  changeRows | Cambia la distribución de filas en una columna dada de un `SortableContainer`.|
|CHANGE_SORTABLE_PROPS| `{id, parent, prop, value}` | changeSortableProps | Actualiza el estado de un `DaliBoxSortable`.|
|CHANGE_UNIT_NUMBER| `{id, value}` | changeUnitNumber | Cambia el numero de unidad de una vista.|
|DELETE_BOX| `{id, parent, container, children}` | deleteBox | Borra un `DaliBox`.|
|DELETE_CONTAINED_VIEW| `{ids, boxes, parent}` | deleteContainedView | Borra una vista contenida.|
|DELETE_NAV_ITEM| `{ ids, parent, boxes, containedViews, linkedBoxes }` | deleteNavItem | Borra una vista.|
|DELETE_RICH_MARK| `{ id, parent, cvid, state }` | deleteRichMark | Borra una marca.|
|DELETE_SORTABLE_CONTAINER| `{ ids parent, children }` | deleteSortableContainer | Borra un `SortableContainer`.|
|DROP_BOX| `{ id, row, col }` | dropBox | Suelta caja en una celda de un `DaliBoxSortable`.|
|DUPLICATE_BOX| `{id, parent, container, children, newIds, newId }` | duplicateBox | Duplica un `DaliBox`, incluyendo sus descendientes.|
|EDIT_RICH_MARK| `{ parent, state, mark, oldConnection, newConnection }` | editRichMark | Edita una marca.|
|EXPAND_NAV_ITEM| `{id, value}` | expandNavItem | Expande una sección.|
|FETCH_VISH_RESOURCES_SUCCESS| `{result}` | fetchVishResourcesSuccess | Resultado de importar recursor de VISH.|
|IMPORT_STATE| `{state}`| importState | Importa estado.
|INDEX_SELECT| `{id}` | selectIndex | Selecciona una vista/vista contenida para editarla en el índice.
|MOVE_BOX| `{id, x, y, position, parent, container}` | moveBox | Asigna una nueva posición a un `DaliBox`.
|REMOVE_NAV_ITEM| `{ids, parent, boxes}` | deleteNavItem | Borra una vista.|
|REORDER_BOXES| `{ parent, container, order }` | reorderBoxes | Reordena las cajas dentro de un mismo parent.|
|REORDER_SORTABLE_CONTAINER| `{ ids, parent }` | reorderSortableContainer | Reordena las distintas filas de un `DaliBoxSortable`.|
|REORDER_NAV_ITEM| `{ id, newParent, oldParent, idsInOrder, childrenInOrder }` | reorderNavItem | Reordena las vistas (se pueden cambiar las relaciones de parentesco).|
|RESIZE_BOX| `{ id, widthButton, heightButton }` | resizeBox | reorderNavItem | Cambia el tamaño de un `DaliBox`).|
|RESIZE_SORTABLE_CONTAINER| `{id, parent, height}` | resizeSortableContainer | Cambia el tamaño de un `SortableContainer`.|
|SELECT_BOX| `{id}` | selectBox | selecciona un `DaliBox`.|
|SELECT_CONTAINED_VIEW| `{id}` | selectContainedView | Selecciona una vista contenida.|
|SELECT_NAV_ITEM| `{id}` | selectNavItem | Selecciona una vista.|
|SET_BUSY| `{value, msg}` | setBusy | Servidor ocupado.|
|TOGGLE_NAV_ITEM| `{id}` | toggleNavItem | Axpande/pliega una seccion.|
|TOGGLE_TEXT_EDITOR| `{caller, value}` | toggleTextEditor | Activa la edición de texto de un `DaliBox`.|
|UPDATE_BOX| `{id, content, toolbar, state}` | updateBox | Actualiza el contenido de un `DaliBox`. |
|UPDATE_TOOLBAR| `{id, tab, accordions, name, value}` | updateToolbar | Actualiza la barra de herramientas, ya sea porque cambia la distribución de botones o alguno de sus valores.|
|UPLOAD_IMAGE| `{url}` | uploadImage | Sube una imagen.|
|VERTICALLY_ALIGN_BOX| `{id, verticalAlign}` | verticallyAlignBox | Alínea verticalmente una `DaliBox`


A continuación se presenta la lista detallada de los tipos ("type") de acciones usadas en el proyecto y una tabla con las propiedades de la carga ("payload"), junto con una breve descripción:

- **ADD_BOX**
	* **Descripción**: Crea una `DaliBox` o una `DaliBoxSortable`.
    * **Uso**: ``{type: ADD_BOX, payload: {ids, draggable, resizable, content, toolbar, config, state, initialParams}``
    
        |Propiedad | Descripción | Ejemplo|
        |---  |---  |--- |
        |ids  | Identificadores únicos del `parent`, el `container` y la `DaliBox` en sí | `{id: "bo-1503570010369", parent: "bs-1497983247797", container: "sc-1503570010368"}`|
        |draggable  | Valor booleano que indica si la nueva caja es arrastrable| `false` |
        |resizable  | Valor booleano que indica si la nueva caja es redimensionable| `false` |
        |content  | Contenido a renderizar por la caja. Se obtiene empleando la API de plugins. | ... |
        |toolbar  | Barra de herramientas de la caja. Se obtiene empleando la API de plugins.| `main: {__name: "Main", accordions: {…}}` |
        |config  | Configuración inicial del plugin.  Se obtiene empleando la API de plugins. | `{category: "image", displayName: "Imagen Básica", flavor: "react", icon: "image", ...}` |
        |state  | Estado inicial de la caja. Se obtiene empleando la API de plugins. | `{url: "/images/placeholder.png"}` |
        |initialParams  | Parámetros necesarios para configurar la caja. Se obtienen empleando la API de plugins | `{position: 'relative', row: undefined, col: undefined, width: "25%", isDefaultPlugin: false, height: 'auto'}` |

        
- **ADD_NAV_ITEM**
	* **Descripción**: Añade una vista
    * **Uso**: ``{type: ADD_NAV_ITEM, payload: { id, name, parent, type, position, hasContent }}``
        
        |Propiedad|Descripción| Ejemplo|
        |---  |---  |--- |
        |id  | Identificador único de la nueva vista | `pa-542293423423482` |
        |name  | Nombre a mostrar de la nueva vista | `Página 1` |
        |parent  |Vista inmediatamente superior | `0` (ninguna) |
        |type  | Tipo de `NavItem`: `document`, `slide` o `section` | [] |
        |position  |Posición que ocupa en el árbol de vistas| 1 |
        |hasContent  | Si la vista podrá tener contenido | `true` |
        
- **ADD_RICH_MARK**
	* **Descripción**: Añade una marca
    * **Uso**: ``{type: ADD_RICH_MARK, payload: {parent, mark, state}}``
        
        |Propiedad|Descripción| Ejemplo|
        |---  |---  |--- |
        |parent  |Identificador único del `DaliBox` en la que se sitúa la marca| `bo-2726282760493` |
        |mark  | Información de la marca | { id: 'rm-123567890123', title: 'Nueva marca', connectMode: 'existing', connection: 'pa-9862763413223', displayMode: 'navigate', value: '45.4,34.3', color: '#333333'}` |
        |state  |Nuevo estado de la `DaliBox` con las marcas actualizadas|`{url: '...', __ marks: { rm-123567890123: {...}}}`|
        
    ***[Ver apartado de creación de marcas en Plugins Enriquecidos](https://github.com/ ging/dali_editor/wiki/RichPlugins)
        
- **CHANGE_COLS**
	* **Descripción**: Cambia la distribución de columnas en un `SortableContainer`.
    * **Uso**: ``{type: CHANGE_COLS, payload: {id, parent, distribution, boxesAffected}}``
        
        |Propiedad|Descripción| Ejemplo|
        |---  |---  |--- |
        |id  | Identificador unico del `SortableContainer` en edición | `sc-313456765342` |
        |parent  | Identificador unico del `DaliBoxSortable` en edición | `bs-983456765342`|
        |distribution  | Array de distribución de columnas | Dos columnas cada una 50% del ancho `[50,50]` |
        |boxesAffected  | Las `DaliBox` en el mismo `SortableContainer`| `['bo-423423423', 'bo-1034934834']` |
        
- **CHANGE_CONTAINED_VIEW_NAME**
	* **Descripción**: Cambia la distribución de filas en una columna dada de un `SortableContainer`.
    * **Uso**: ``{type: CHANGE_CONTAINED_VIEW_NAME, payload: {id, title}}``
        
        |Propiedad|Descripción| Ejemplo|
        |---  |---  |--- |
        |id  | Identificador único de la vista contenida a renombrar | `cv-453845734857839`  |
        |title  |Nuevo nombre | `Mi vista contenida` |
        
- **CHANGE_GLOBAL_CONFIG**
	* **Descripción**: Edita la configuración global.
    * **Uso**: ``{type: CHANGE_GLOBAL_CONFIG, payload: {prop, value}}``
        
        |Propiedad|Descripción| Ejemplo|
        |---  |---  |--- |
        |prop  | Propiedad global que se desea modificar | `title` |
        |value  |Nuevo valor de la propiedad | `Curso de programación` |
        
      ***En la [página de GlobalConfig](https://github.com/ ging/dali_editor/wiki/GlobalConfig) se pueden ver todas las propiedades disponibles.
      
      ***Si deseamos modificar todo el estado de una vez, podemos pasar como prop `STATE` y como value el nuevo estado completo.
        
- **CHANGE_NAV_ITEM_NAME**
	* **Descripción**: Renombra una vista contenida
    * **Uso**: ``{type: CHANGE_NAV_ITEM_NAME, payload: {id, title}}``
        
        |Propiedad|Descripción| Ejemplo|
        |---  |---  |--- |
        |id  | Identificador único de la vista a renombrar | `pa-453845734857839`  |
        |title  |Nuevo nombre | `Página 7` |
        
- **CHANGE_ROWS**
	* **Descripción**: Cambia la distribución de filas en una columna dada de un `SortableContainer`.
    * **Uso**: ``{type: CHANGE_ROWS, payload: {id, parent, column, distribution, boxesAffected}}``
        
        |Propiedad|Descripción| Ejemplo|
        |---  |---  |--- |
        |id  | Identificador unico del `SortableContainer` en edición | `sc-313456765342` |
        |parent  | Identificador unico del `DaliBoxSortable` en edición | `bs-983456765342`|
        |column  | Número de columna en el que se encuentran dichas filas | Primera columna `0` |
        |distribution  | Array de distribución de filas | Dos filas cada una 50% del alto `[50,50]` |
        |boxesAffected  | Las `DaliBox` en el mismo `SortableContainer`| `['bo-423423423', 'bo-1034934834']` |        
        
- **CHANGE_SORTABLE_PROPS**
	* **Descripción**: Actualiza el estado de un `DaliBoxSortable`.
    * **Uso**: ``{type: CHANGE_SORTABLE_PROPS, payload: {id, parent, prop, value}}``
        
        |Propiedad|Descripción| Ejemplo|
        |---  |---  |--- |
        |id  | Identificador unico del `SortableContainer` en edición | `sc-313456765342` |
        |parent  | Identificador unico del `DaliBoxSortable` en edición | `bs-983456765342`|
        |prop  |Propiedad a modificar| `textAlign` |
        |value  |Nuevo valor para esa propiedad| `left`|
        
- **CHANGE_UNIT_NUMBER**
	* **Descripción**: Cambia el numero de unidad de una vista.
    * **Uso**: ``{type: CHANGE_UNIT_NUMBER, payload: {id, value}}``
        
        |Propiedad|Descripción| Ejemplo|
        |---  |---  |--- |
        |id  | Identificador único de la vista a modificar | `pa-453845734857839`  |
        |value  |Nuevo valor de la unidad | `2` |

- **DELETE_BOX**
	* **Descripción**: Borra un `DaliBox`.
    * **Uso**: ``{type: DELETE_BOX, payload: {id, parent, container, children}}``
        
        |Propiedad|Descripción| Ejemplo|
        |---  |---  |--- |
        |id  | Identificador único del `DaliBox` a eliminar | `bo-4343253665656` |
        |parent  | Identificador único del padre de la `DaliBox`, puede ser un `DaliBoxSortable` o una vista del tipo `slide` | `bs-4564564564456` o `pa-3453453545654`| 
        |container  |Identificador único del contenedor de la `DaliBox`, puede ser un `SortableContainer` ó 0 si es una caja flotante (en `slides`)| `0` ó `sc-55756755675` |
        |children  | Descendientes de la `DaliBox`| [] |
        
- **DELETE_CONTAINED_VIEW**
	* **Descripción**: Borra una vista contenida.
    * **Uso**: ``{type: DELETE_CONTAINED_VIEW, payload: {ids, boxes, parent}}``
        
        |Propiedad|Descripción| Ejemplo|
        |---  |---  |--- |
        |ids  |Identificador único de la vista contenida |`cv-6756847835673673` |
        |boxes  |Cajas de dicha vista contenida| `['bs-246525214562', 'bo-55645636345634', 'bo-75783686583568']` |
        |parent  |`DaliBox` desde la que se enlaza a la vista contenida | `bo-54545345353` |
        
- **DELETE_NAV_ITEM**
	* **Descripción**: Borra una vista.
    * **Uso**: ``{type: DELETE_NAV_ITEM, payload: { ids, parent, boxes, containedViews, linkedBoxes }}``
        
        |Propiedad|Descripción| Ejemplo|
        |---  |---  |--- |
        |id  | | |
        |parent  | | |
        |boxes  | | |
        |containedViews  | | |
        |linkedBoxes  | | |
        
- **DELETE_RICH_MARK**
	* **Descripción**: Edita una marca.
    * **Uso**: ``{type: DELETE_RICH_MARK, payload: { id, parent, cvid, state }}``
        
        |Propiedad|Descripción| Ejemplo|
        |---  |---  |--- |
        |id  | | |
        |parent  | | |
        |cvid  | | |
        |state  | | |


- **DELETE_SORTABLE_CONTAINER**
	* **Descripción**: Borra un `SortableContainer`.
    * **Uso**: ``{type: DELETE_SORTABLE_CONTAINER, payload: { ids, parent, children }}``
        
        |Propiedad|Descripción| Ejemplo|
        |---  |---  |--- |
        |ids  | | |
        |parent  | | |
        |children  | | |

- **DROP_BOX**
	* **Descripción**: Suelta caja en una celda de un `DaliBoxSortable`.
    * **Uso**: ``{type: DROP_BOX, payload: {id, row, col}}``
        
        |Propiedad|Descripción| Ejemplo|
        |---  |---  |--- |
        |id  | | |
        |row  | | |
        |col  | | |

- **DUPLICATE_BOX**
	* **Descripción**: Duplica un `DaliBox`, incluyendo sus descendientes.
    * **Uso**: ``{type: DUPLICATE_BOX, payload: {id, parent, container, children, newIds, newId }}``
        
        |Propiedad|Descripción| Ejemplo|
        |---  |---  |--- |
        |id  | | |
        |parent  | | |
        |container  | | |
        |children  | | |
        |newIds  | | |
        |newId  | | |

- **EDIT_RICH_MARK**
	* **Descripción**: Edita una marca.
    * **Uso**: ``{type: EDIT_RICH_MARK, payload: { parent, state, mark, oldConnection, newConnection }}``
        
        |Propiedad|Descripción| Ejemplo|
        |---  |---  |--- |
        |parent  | | |
        |state  | | |
        |mark  | | |
        |oldConnection  | | |
        |newConnection  | | |

- **EXPAND_NAV_ITEM**
	* **Descripción**: Expande una sección.
    * **Uso**: ``{type: EXPAND_NAV_ITEM, payload: {id, value}}``
        
        |Propiedad|Descripción| Ejemplo|
        |---  |---  |--- |
        |id  | | |
        |value  | | |

- **FETCH_VISH_RESOURCES_SUCCESS**
	* **Descripción**: resultado de importar recursor de VISH.
    * **Uso**: ``{type: FETCH_VISH_RESOURCES_SUCCESS, payload: { result }}``
        
        |Propiedad|Descripción| Ejemplo|
        |---  |---  |--- |
        |result  | | |

- **IMPORT_STATE**
	* **Descripción**: Importa un estado.
    * **Uso**: ``{type: IMPORT_STATE, payload: {state}}``
        
        |Propiedad|Descripción| Ejemplo|
        |---  |---  |--- |
        |state | | |
        
- **INDEX_SELECT**
	* **Descripción**: Selecciona una vista/vista contenida para editarla en el índice.
    * **Uso**: ``{type: IMPORT_STATE, payload: {id}}``
        
        |Propiedad|Descripción| Ejemplo|
        |---  |---  |--- |
        |id | | |        

- **MOVE_BOX**
	* **Descripción**: Asigna una nueva posición a un `DaliBox`.
    * **Uso**: ``{type: MOVE_BOX, payload: {id, x, y, position, parent, container}}``
        
        |Propiedad|Descripción| Ejemplo|
        |---  |---  |--- |
        |id  | | |
        |x  | | |
        |y  | | |
        |position  | | |
        |parent  | | |
        |container  | | |

- **REMOVE_NAV_ITEM**
	* **Descripción**: Borra una vista.
    * **Uso**: ``{type: REMOVE_NAV_ITEM, payload: {ids, parent, boxes}}``
        
        |Propiedad|Descripción| Ejemplo|
        |---  |---  |--- |
        |ids  | | |
        |parent  | | |
        |boxes  | | |

- **REORDER_BOXES**
	* **Descripción**: Reordena las cajas dentro de un mismo parent.
    * **Uso**: ``{type: REORDER_BOXES, payload: { parent, container, order }}``
        
        |Propiedad|Descripción| Ejemplo|
        |---  |---  |--- |
        |parent  | | |
        |container  | | |
        |order  | | |

- **REORDER_NAV_ITEM**
	* **Descripción**: Reordena las vistas (se pueden cambiar las relaciones de parentesco).
    * **Uso**: ``{type: REORDER_NAV_ITEM, payload: { id, newParent, oldParent, idsInOrder, childrenInOrder }}``
        
        |Propiedad|Descripción| Ejemplo|
        |---  |---  |--- |
        |id  | | |
        |newParent  | | |
        |oldParent  | | |
        |idsInOrder  | | |
        |childrenInOrder  | | |

- **REORDER_SORTABLE_CONTAINER**
	* **Descripción**: Reordena los distintas contenedores de un `DaliBoxSortable`.
    * **Uso**: ``{type: REORDER_SORTABLE_CONTAINER, payload: { ids, parent }}``
        
        |Propiedad|Descripción| Ejemplo|
        |---  |---  |--- |
        |ids | | |
        |parent  | | |

- **RESIZE_BOX**
	* **Descripción**: Cambia el tamaño de un `DaliBox`).
    * **Uso**: ``{type: RESIZE_BOX, payload: { id, widthButton, heightButton }}``
        
        |Propiedad|Descripción| Ejemplo|
        |---  |---  |--- |
        |id  | | |
        |widthButton  | | |
        |heightButton  | | |

- **RESIZE_SORTABLE_CONTAINER**
	* **Descripción**: Cambia el tamaño de un `SortableContainer`.
    * **Uso**: ``{type: RESIZE_SORTABLE_CONTAINER, payload: {id, parent, height}}``
        
        |Propiedad|Descripción| Ejemplo|
        |---  |---  |--- |
        |id  | | |
        |parent  | | |
        |height  | | |

- **SELECT_BOX**
	* **Descripción**: Selecciona un `DaliBox`.
    * **Uso**: ``{type: SELECT_BOX, payload: {id}}``
        
        |Propiedad|Descripción| Ejemplo|
        |---  |---  |--- |
        |id  | | |

- **SELECT_CONTAINED_VIEW**
	* **Descripción**: Selecciona una vista contenida.
    * **Uso**: ``{type: SELECT_CONTAINED_VIEW, payload: {id}}``

        |Propiedad|Descripción| Ejemplo|
        |---  |---  |--- |
        |id  | | |

- **SELECT_NAV_ITEM**
	* **Descripción**: Selecciona una vista.
    * **Uso**: ``{type: SELECT_NAV_ITEM, payload: {id}}``

        |Propiedad|Descripción| Ejemplo|
        |---  |---  |--- |
        |id  | | |

- **SET_BUSY**
	* **Descripción**: Servidor ocupado.
    * **Uso**: ``{type: CHANGE_ROWS, payload: {value, msg}}``
        
        |Propiedad|Descripción| Ejemplo|
        |---  |---  |--- |
        |value  | | |
        |msg  | | |

- **TOGGLE_NAV_ITEM**
	* **Descripción**: Expande/pliega una seccion.
    * **Uso**: ``{type: TOGGLE_NAV_ITEM, payload: {id}}``
        
        |Propiedad|Descripción| Ejemplo|
        |---  |---  |--- |
        |id  | | |

- **TOGGLE_TEXT_EDITOR**
	* **Descripción**: Activa la edición de texto de un `DaliBox`.
    * **Uso**: ``{type: TOGGLE_TEXT_EDITOR, payload: {caller, value}}``
        
        |Propiedad|Descripción| Ejemplo|
        |---  |---  |--- |
        |caller  | | |
        |value  | | |


- **UPDATE_BOX**
	* **Descripción**: Actualiza el contenido de un `DaliBox`.
    * **Uso**: ``{type: UPDATE_BOX, payload: {id, content, toolbar, state}}``

        |Propiedad|Descripción| Ejemplo|
        |---  |---  |--- |
        |id  | | |
        |content  | | |
        |toolbar  | | |
        |state  | | |

- **UPDATE_TOOLBAR**
	* **Descripción**: Actualiza la barra de herramientas, ya sea porque cambia la distribución de botones o alguno de sus valores.
    * **Uso**: ``{type: UPDATE_TOOLBAR, payload: {id, tab, accordions, name, value}}``
        
        |Propiedad|Descripción| Ejemplo|
        |---  |---  |--- |
        |id  | | |
        |tab  | | |
        |accordions  | | |
        |name  | | |
        |value  | | |

- **UPLOAD_IMAGE**
	* **Descripción**: Sube una imagen.
    * **Uso**: ``{type: UPLOAD_IMAGE, payload: {url}}``
        
        |Propiedad|Descripción| Ejemplo|
        |---  |---  |--- |
        |url  | | |

- **VERTICALLY_ALIGN_BOX**
	* **Descripción**: Alínea verticalmente una `DaliBox`.
    * **Uso**: ``{type: CHANGE_ROWS, payload: {id, verticalAlign}}``
        
        |Propiedad|Descripción| Ejemplo|
        |---  |---  |--- |
        |id  | | |
        |verticalAlign  | | |