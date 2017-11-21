## Introducción
Una de las principales características de Redux es que se basa en la inmutabilidad, es decir, cuando se quiere cambiar un objeto, no se le asigna el nuevo valor que se desee sino que se recrea por completo el objeto con el valor actualizado (el objeto no muta). La ventaja de esto es que se puede saber si el objeto ha mutado de manera inmediata (comparando por referencia en vez de por valor, y cuanto más profundo es el objeto, más se nota la diferencia) y si se tiene una librería gráfica que es capaz de repintar de manera eficiente la interfaz (como es el caso de React), se puede apreciar una mejora considerable del rendimiento general de la aplicación. 

Para cambiar el estado, principalmente se usa la función [`Object.assign`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/assign) y la notación dispersa ([`...`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_operator)), ambas características definidas en las versiones 6 y 7 de Ecmascript, por lo que aún no están soportadas por todos los navegadores y se tienen que usar funciones traductoras al compilar para asegurar la compatibilidad. Sin embargo, esto no puede usarse en todos los casos necesarios y hay veces que lo que se hace es directamente asignar el nuevo objeto a la porción del estado deseado (por ejemplo, si se quiere reordenar un array de índices).

Para saber exactamente cómo funcionan estas dos características, lo mejor es consultar la documentación, pero a grandes rasgos lo que hacen es fusionar dos objetos y devolver uno nuevo, en el caso de `Object.assign`, el primer parámetro es un objeto vacío (es el que se devuelve y se rellena con el resultado de la función), el segundo es el objeto original (la parte del estado correspondiente) y el tercero es un objeto con las propiedades del segundo que se desean cambiar y sus nuevos valores. En el caso de la notación dispersa, se usa para indicar que se deben copiar todas las propiedades del objeto indicado y añadir las siguientes a un objeto nuevo (generalmente se usa para añadir elementos a un array). Sin embargo, se puede ver rápidamente que en el caso de querer borrar un elemento de un array, lo más sencillo es devolver uno nuevo filtrando el elemento no deseado.

Por otra parte, según las guías de diseño de Redux, es recomendable no tratar al estado como un árbol gigantesco de objetos sino de una manera algo más parecida a una base de datos, donde se tiene constancia de los identificadores de los objetos por un lado y de los mismos por otro. Esto ha demostrado ser cómodo en algunas ocasiones, ya que por ejemplo es muy sencillo saber el total de `EditorBox` que hay en una vista en un momento dado, recorrerlos o saber las relaciones de parentesco que hay entre ellos, dado que se guardan los identificadores de los `EditorBox` hijos y luego se dispone de un diccionario con todos ellos para acceder a sus datos en concreto.

## Descripción
A continuación, se puede observar un estado de ejemplo y tras ello, una breve descripción de los elementos más relevantes.

```javascript
{
    "present":{
        "globalConfig":{
            "title": "Título Curso",
            "author": "Autor",
            "canvasRatio": 1.7777777777777777,
            "age":{
                "max": 100,
                "min": 14},
            "typicalLearningTime":{
                "h": "5",
                "m": "3",
                "s": 0
            },
            "difficulty":"easy",
            "rights":"Public Domain",
            "description":"Descripción",
            "language":"es",
            "keywords":[{"id":1,"text":"curso"},{"id":2,"text":"iniciación"},{"id":3,"text":"Biología"}],
            "version":"1.0.0",
            "status":"draft",
            "context":"school",
            "visorNav":{
                "player":true,
                "sidebar":true
            },
            "modifiedState":true,
            "showAlert":false
        },
        "imagesUploaded":[],
        "boxesById":{
            "bs-1497983247797":{
                "id":"bs-1497983247797",
                "parent":"pa-1497983247795",
                "container":0,
                "level":-1,
                "col":0,
                "row":0,
                "position":{
                    "x":0,
                    "y":0,
                    "type":"relative"
                },
                "draggable":false,
                "resizable":false,
                "showTextEditor":false,
                "fragment":{},
                "children":["sc-1503616746077"],
                "sortableContainers":{
                    "sc-1503616746077":{
                        "children":["bo-1503616746079"],
                        "style":{"padding":"0px","borderColor":"#ffffff","borderWidth":"0px","borderStyle":"solid","opacity":"1","textAlign":"center","className":""},
                        "height":"auto",
                        "key":"",
                        "colDistribution":[100],
                        "cols":[[100]]
                    }
                },
                "containedViews":[]
            },
            "bo-1503616746079":{
                "id":"bo-1503616746079",
                "parent":"bs-1497983247797",
                "container":"sc-1503616746077",
                "level":0,
                "col":0,
                "row":0,
                "position":{
                    "x":0,
                    "y":0,
                    "type":"relative"
                },
                "content":{
                    "type":"div",
                    "key":null,
                    "ref":null,
                    "props":{
                        "className":"dropableRichZone",
                        "children":[{"type":"img","key":null,"ref":null,"props":{"className":"basicImageClass","style":{"height":"100%","width":"100%"},"src":"/images/placeholder.png"},"_owner":null,"_store":{}},[{"key":"rm-1503616750874","ref":null,"props":{"style":{"position":"absolute","top":"49.02%","left":"53.41%"},"color":"#222222","idKey":"rm-1503616750874","title":"Nueva marca 1"},"_owner":null,"_store":{}}]]},"_owner":null,"_store":{}
                },
                "draggable":true,
                "resizable":false,
                "showTextEditor":false,
                "fragment":{},
                "children":[],
                "sortableContainers":{},
                "containedViews":["cv-1503616750874"]
            },
            "bs-1503616750877":{
                "id":"bs-1503616750877",
                "parent":"cv-1503616750874",
                "container":0,
                "level":-1,
                "col":0,
                "row":0,
                "position":{
                    "x":0,
                    "y":0,
                    "type":"relative"
                },
                "draggable":false,
                "resizable":false,
                "showTextEditor":false,
                "fragment":{},
                "children":[],
                "sortableContainers":{},
                "containedViews":[]}
            },
        "boxSelected":"bo-1503616746079",
        "boxLevelSelected":0,
        "indexSelected":"pa-1497983247795",
        "navItemsIds":["se-1467887497411","pa-1497983247795"],
        "navItemSelected":"pa-1497983247795",
        "navItemsById":{
            "0":{
                "id":0,
                "children":["se-1467887497411"],
                "boxes":[],
                "level":0,
                "type":"",
                "hidden":false
            },
            "se-1467887497411":{
                "id":"se-1467887497411",
                "name":"Sección",
                "isExpanded":true,
                "parent":0,
                "linkedBoxes":{},
                "children":["pa-1497983247795"],
                "unitNumber":1,
                "hidden":false,
                "boxes":[],
                "level":1,
                "type":"section",
                "extraFiles":{},
                "header":{
                    "elementContent":{
                        "documentTitle":"",
                        "documentSubTitle":"",
                        "numPage":""},
                    "display":{
                        "courseTitle":"hidden",
                        "documentTitle":"expanded",
                        "documentSubTitle":"hidden",
                        "breadcrumb":"reduced",
                        "pageNumber":"hidden"}
                    }
                },
            "pa-1497983247795":{
                "id":"pa-1497983247795",
                "name":"Página",
                "isExpanded":true,
                "parent":"se-1467887497411",
                "linkedBoxes":{},
                "children":[],
                "boxes":["bs-1497983247797"],
                "level":2,
                "type":"document",
                "unitNumber":1,
                "hidden":false,
                "extraFiles":{},
                "header":{
                    "elementContent":{
                        "documentTitle":"",
                        "documentSubTitle":"",
                        "numPage":""
                    },
                    "display":{
                        "courseTitle":"hidden",
                        "documentTitle":"expanded",
                        "documentSubTitle":"hidden",
                        "breadcrumb":"reduced",
                        "pageNumber":"hidden"
                    }
                }
            }
        },
        "containedViewsById":{
            "cv-1503616750874":{
                "id":"cv-1503616750874",
                "parent":{
                    "bo-1503616746079":["rm-1503616750874"]
                },
                "name":"Nueva marca 1",
                "boxes":["bs-1503616750877"],
                "type":"document",
                "extraFiles":{},
                "header":{
                    "elementContent":{
                        "documentTitle":"Vista Contenida 1",
                        "documentSubTitle":"",
                        "numPage":""},
                    "display":{
                        "courseTitle":"hidden",
                        "documentTitle":"expanded",
                        "documentSubTitle":"hidden",
                        "breadcrumb":"reduced",
                        "pageNumber":"hidden"
                    }
                }
            }
        },
        "containedViewSelected":0,
        "displayMode":"list",
        "toolbarsById":{
            "se-1467887497411":{
                "id":"se-1467887497411",
                "controls":{
                    "main":{
                        "__name":"Main",
                        "accordions":{
                            "basic":{
                                "__name":"Generales",
                                "icon":"settings",
                                "buttons":{
                                    "page_display":{
                                        "__name":"Previsualizar / exportar",
                                        "type":"checkbox",
                                        "checked":true,
                                        "autoManaged":false
                                    },
                                    "navitem_name":{
                                        "__name":"Nombre documento",
                                        "type":"text",
                                        "autoManaged":false
                                    }
                                }
                            },
                            "header":{
                                "__name":"Cabecera",
                                "icon":"format_color_text",
                                "buttons":{
                                    "display_title":{
                                        "__name":"Título Curso",
                                        "type":"checkbox",
                                        "checked":false,
                                        "autoManaged":false
                                    },
                                    "display_pagetitle":{
                                        "__name":"Título",
                                        "type":"checkbox",
                                        "checked":true,
                                        "autoManaged":false
                                    },
                                    "pagetitle_name":{
                                        "__name":"custom_title",
                                        "type":"conditionalText",
                                        "associatedKey":"display_pagetitle",
                                        "value":"",
                                        "autoManaged":false,
                                        "display":true
                                    },
                                    "display_pagesubtitle":{
                                        "__name":"Subtítulo",
                                        "type":"checkbox",
                                        "checked":false,
                                        "autoManaged":false
                                    },
                                    "pagesubtitle_name":{
                                        "__name":"custom_subtitle",
                                        "type":"conditionalText",
                                        "associatedKey":"display_pagesubtitle"
                                        "value":"",
                                        "autoManaged":false,
                                        "display":true
                                    },
                                    "display_breadcrumb":{
                                        "__name":"Breadcrumb",
                                        "type":"checkbox",
                                        "checked":true,
                                        "autoManaged":false
                                    },
                                    "display_pagenumber":{
                                        "__name":"Nº Página",
                                        "type":"checkbox",
                                        "checked":false,
                                        "autoManaged":false
                                    },
                                    "pagenumber_name":{
                                        "__name":"custom_pagenum",
                                        "type":"conditionalText",
                                        "associatedKey":"display_pagenumber",
                                        "value":"",
                                        "autoManaged":false,
                                        "display":true
                                    }
                                }
                            },
                            "__extra":{
                                "__name":"Alias",
                                "icon":"rate_review",
                                "buttons":{
                                    "alias":{
                                        "__name":"Alias",
                                        "type":"text",
                                        "value":"",
                                        "autoManaged":true,
                                        "isAttribute":true
                                    }
                                }
                            }
                        }
                    }
                },"config":{
                    "displayName":"Sección"
                },
                "state":{}
            },
            "pa-1497983247795":{
                "id":"pa-1497983247795",
                "controls":{
                    "main":{"
                        __name":"Main",
                        "accordions":{
                            "basic":{
                                "__name":"Generales",
                                "icon":"settings",
                                "buttons":{
                                    "page_display":{
                                        "__name":"Previsualizar / exportar",
                                        "type":"checkbox",
                                        "checked":true,
                                        "autoManaged":false
                                    },
                                    "navitem_name":{
                                        "__name":"Nombre documento",
                                        "type":"text",
                                        "value":"Página",
                                        "autoManaged":false
                                    }
                                }
                            },
                            "header":{
                                "__name":"Cabecera",
                                "icon":"format_color_text",
                                "buttons":{
                                    "display_title":{
                                        "__name":"Título Curso",
                                        "type":"checkbox",
                                        "checked":false,
                                        "autoManaged":false
                                    },
                                    "display_pagetitle":{
                                        "__name":"Título Página",
                                        "type":"checkbox",
                                        "checked":true,
                                        "autoManaged":false
                                    },
                                    "pagetitle_name":{
                                        "__name":"custom_title",
                                        "type":"conditionalText",
                                        "associatedKey":"display_pagetitle",
                                        "value":"",
                                        "autoManaged":false,
                                        "display":true
                                    },
                                    "display_pagesubtitle":{
                                        "__name":"Subtítulo",
                                        "type":"checkbox",
                                        "checked":false,
                                        "autoManaged":false
                                    },
                                    "pagesubtitle_name":{
                                        "__name":"custom_subtitle",
                                        "type":"conditionalText",
                                        "associatedKey":"display_pagesubtitle",
                                        "value":"",
                                        "autoManaged":false,
                                        "display":true
                                    },
                                    "display_breadcrumb":{
                                        "__name":"Breadcrumb",
                                        "type":"checkbox",
                                        "checked":true,
                                        "autoManaged":false
                                    },
                                    "display_pagenumber":{
                                        "__name":"Nº Página",
                                        "type":"checkbox",
                                        "checked":false,
                                        "autoManaged":false
                                    },
                                    "pagenumber_name":{
                                        "__name":"custom_pagenum",
                                        "type":"conditionalText",
                                        "associatedKey":"display_pagenumber",
                                        "value":"",
                                        "autoManaged":false,
                                        "display":true
                                    }
                                }
                            },
                            "__extra":{
                                "__name":"Alias",
                                "icon":"rate_review",
                                "buttons":{
                                    "alias":{
                                        "__name":"Alias",
                                        "type":"text",
                                        "value":"",
                                        "autoManaged":true,
                                        "isAttribute":true
                                    }
                                }
                            }
                        }
                    }
                },
                "config":{
                    "displayName":"Documento"
                },
                "state":{}
            },
            "bs-1497983247797":{
                "id":"bs-1497983247797",
                "controls":{
                    "main":{
                        "__name":"Main",
                        "accordions":{}
                    }
                },"
                config":{
                    "displayName":"Contenedor"
                },
                "state":{},
                "showTextEditor":false
            },
            "bo-1503616746079":{
                "id":"bo-1503616746079",
                "controls":{
                    "main":{
                        "__name":"Main",
                        "accordions":{
                            "basic":{
                                "__name":"Fuente",
                                "icon":"link",
                                "buttons":{
                                    "url":{
                                        "__name":"URL",
                                        "type":"vish_provider",
                                        "value":"/images/placeholder.png",
                                        "autoManaged":false
                                    }
                                }
                            },
                            "style":{
                                "__name":"Estilo caja",
                                "icon":"palette",
                                "buttons":{
                                    "padding":{
                                        "__name":"Padding",
                                        "type":"number",
                                        "value":0,
                                        "min":0,
                                        "max":100,
                                        "autoManaged":true
                                    },
                                    "backgroundColor":{
                                        "__name":"Color de fondo",
                                        "type":"color",
                                        "value":"#ffffff",
                                        "autoManaged":true
                                    },
                                    "borderWidth":{
                                        "__name":"Grosor de borde",
                                        "type":"number",
                                        "value":0,
                                        "min":0,
                                        "max":10,
                                        "autoManaged":true
                                    },
                                    "borderStyle":{
                                        "__name":"Estilo de borde",
                                        "type":"radio",
                                        "value":"solid",
                                        "options":["none","hidden","dotted","dashed","solid","double","groove","ridge","inset","outset","initial","inherit"],
                                        "autoManaged":true
                                    },
                                    "borderColor":{
                                        "__name":"Color de borde",
                                        "type":"color",
                                        "value":"#000000",
                                        "autoManaged":true
                                    },
                                    "borderRadius":{
                                        "__name":"Radio",
                                        "type":"number",
                                        "value":0,
                                        "min":0,
                                        "max":50,
                                        "autoManaged":true
                                    },
                                    "opacity":{
                                        "__name":"Opacidad",
                                        "type":"range",
                                        "value":1,
                                        "min":0,
                                        "max":1,
                                        "step":0.01,
                                        "autoManaged":true
                                    }
                                }
                            },
                            "__sortable":{
                                "key":"structure",
                                "__name":"Estructura",
                                "icon":"border_all",
                                "buttons":{
                                    "__width":{
                                        "__name":"Anchura",
                                        "type":"number",
                                        "displayValue":25,
                                        "value":25,
                                        "step":5,
                                        "units":"%",
                                        "auto":false,
                                        "autoManaged":true
                                    },
                                    "__height":{
                                        "__name":"Altura",
                                        "type":"text",
                                        "displayValue":"auto",
                                        "value":"20",
                                        "step":5,
                                        "units":"%",
                                        "auto":true,
                                        "autoManaged":true
                                    },
                                    "__rotate":{
                                        "__name":"Rotar (º)",
                                        "type":"range",
                                        "value":0,
                                        "min":0,
                                        "max":360,
                                        "autoManaged":false
                                    },
                                    "__position":{
                                        "__name":"Posicionamiento",
                                        "type":"radio",
                                        "value":"relative",
                                        "options":["absolute","relative"],
                                        "autoManaged":true
                                    }
                                }
                            },
                            "z__extra":{
                                "__name":"Alias",
                                "icon":"rate_review",
                                "buttons":{
                                    "alias":{
                                        "__name":"Alias",
                                        "type":"text",
                                        "value":"",
                                        "autoManaged":true,
                                        "isAttribute":true
                                    }
                                }
                            },
                            "__marks_list":{
                                "key":"marks_list",
                                "__name":"Lista de marcas",
                                "icon":"room",
                                "buttons":{}
                            }
                        }
                    }
                },
                "config":{
                    "name":"HotspotImages",
                    "displayName":"Imagen enriquecida",
                    "category":"image",
                    "needsConfigModal":false,
                    "needsConfirmation":false,
                    "needsTextEdition":false,
                    "needsXMLEdition":false,
                    "allowFloatingBox":true,
                    "icon":"image",
                    "iconFromUrl":false,
                    "isRich":true,
                    "marksType":[{
                        "name":"Posición",
                        "key":"value",
                        "format":"[x,y]",
                        "default":"0,0",
                        "defaultColor":"#222222"
                    }],
                    "flavor":"react",
                    "needsPointerEventsAllowed":false,
                    "limitToOneInstance":false
                    },
                    "state":{
                        "url":"/images/placeholder.png",
                        "__marks":{
                            "rm-1503616750874":{
                                "id":"rm-1503616750874",
                                "title":"Nueva marca 1",
                                "connectMode":"new",
                                "connection":"cv-1503616750874",
                                "displayMode":"navigate",
                                "value":"49.02,53.41",
                                "color":"#222222"
                            }
                        }
                    },
                    "showTextEditor":false
                },
                "cv-1503616750874":{
                    "id":"cv-1503616750874",
                    "controls":{
                        "main":{
                            "__name":"Main",
                            "accordions":{
                                "basic":{
                                    "__name":"Generales",
                                    "icon":"settings",
                                    "buttons":{
                                        "page_display":{
                                            "__name":"Previsualizar / exportar",
                                            "type":"checkbox",
                                            "checked":true,
                                            "autoManaged":false
                                        },
                                        "navitem_name":{
                                            "__name":"Nombre documento",
                                            "type":"text",
                                            "value":"Vista Contenida 1",
                                            "autoManaged":false
                                        }
                                    }
                                },
                                "header":{
                                    "__name":"Cabecera",
                                    "icon":"format_color_text",
                                    "buttons":{
                                        "display_title":{
                                            "__name":"Título Curso",
                                            "type":"checkbox",
                                            "checked":false,
                                            "autoManaged":false
                                        },
                                        "display_pagetitle":{
                                            "__name":"Título Documento",
                                            "type":"checkbox",
                                            "checked":true,
                                            "autoManaged":false
                                        },
                                        "pagetitle_name":{
                                            "__name":"custom_title",
                                            "type":"conditionalText",
                                            "associatedKey":"display_pagetitle",
                                            "value":"",
                                            "autoManaged":false,
                                            "display":true
                                        },
                                        "display_pagesubtitle":{
                                            "__name":"Subtítulo",
                                            "type":"checkbox",
                                            "checked":false,
                                            "autoManaged":false
                                        },
                                        "pagesubtitle_name":{
                                            "__name":"custom_subtitle",
                                            "type":"conditionalText",
                                            "associatedKey":"display_pagesubtitle",
                                            "value":"",
                                            "autoManaged":false,
                                            "display":true
                                        }
                                    }
                                },
                                "z__extra":{
                                    "__name":"Alias",
                                    "icon":"rate_review",
                                    "buttons":{
                                        "alias":{
                                            "__name":"Alias",
                                            "type":"text",
                                            "value":"",
                                            "autoManaged":true,
                                            "isAttribute":true
                                        }
                                    }
                                }
                            }
                        }
                    },
                    "config":{
                        "displayName":"Documento: Vista Contenida"
                    },
                    "state":{
                        "url":"/images/placeholder.png",
                        "__marks":{
                            "rm-1503616750874":{
                                "id":"rm-1503616750874",
                                "title":"Nueva marca 1",
                                "connectMode":"new",
                                "connection":"cv-1503616750874",
                                "displayMode":"navigate",
                                "value":"49.02,53.41",
                                "color":"#222222"
                            }
                        }
                    }
                },
                "bs-1503616750877":{
                    "id":"bs-1503616750877",
                    "controls":{
                        "main":{
                            "__name":"Main",
                            "accordions":{}
                        }
                    },
                    "config":{
                        "displayName":"Contenedor"
                    },
                    "state":{},
                    "showTextEditor":false
                }
            },
            "isBusy":{
                "value":false,
                "msg":"La operación se ha realizado correctamente"
            },
            "fetchVishResults":{
                "results":[]
            }
    }
}
```

- Todo está englobado en el objeto _present_ porque cuando la aplicación se está ejecutando, en realidad se guarda el estado actual, el pasado, el futuro y el historial de acciones, para poder deshacerlas y rehacerlas.
- _globalConfig_ es un diccionario que contiene la configuración global del proyecto. En la sección de [Configuración Global](https://github.com/ging/ediphy/wiki/GlobalConfig) se explica cada una de las propiedades
- _boxesById_ es un diccionario que contiene todas los `EditorBox` usando su identificador como clave. Se puede apreciar que  cada una tiene mucha información entre la que destaca:
 - _id_: si se trata de un `EditorBox`, el identificador empieza por "bo-", si es un `EditorBoxSortable`, por "bs-".
 - _parent_: el identificador del padre. Puede ser tanto una vista (página o sección) como otro `EditorBox`.
 - _container_: el identificador del contenedor. Si es hijo de un `EditorBox`, estará alojado en un `SortableContainer` y esta propiedad guarda el identificador del mismo (este `SortableContainer` y probablemente otros aparecerán como hijos del  `EditorBox` padre.
 - _children_: array de identificadores de hijos (se refiere a `SortableContainer`, no a `EditorBox`).
 - _sortableContainers_: diccionario que contiene la definición de todos los `SortableContainer` hijos del `EditorBox` actual. Estos tienen un array de identificadores (esta vez de `EditorBox`), altura y distribución de filas y columnas del `SortableContainer`.
 - _content_: JSON que describe el HTML de la plantilla del plugin.
 - _text_: variable que guarda la salida exacta del CKEditor para reestablecerla al volver a editar. Sólo se usa si el plugin ha activado la edición de texto.
 - _draggable_: Booleano que indica si se puede arrastrar dentro de su contenedor.
 - _resizable_: Booleano que indica si se puede modificar su tamaño manualmente.
 - _col_: Número de columna en el que está dentro de su `SortableContainer`.
 - _row_: Número de fila en el que está dentro de su `SortableContainer`.
 - _position_: Diccionario que incluye información sobre el posicionamento de un `EditorBox`. Concretamente:
    - _x_: Posición **x**.
    - _y_: Posición **y**.
    - _type_: Puede ser una caja flotante (`absolute`) o ordenada (`relative`)
- _boxSelected_ almacena el identificador del `EditorBox` seleccionado o -1 si no hay ninguno.
- _boxes_ es un array con todos los identificadores de todos los `EditorBox` en el curso.
- _navItemsIds_ es un array con todos los identificadores de todas las vistas (páginas y secciones) del curso.
- _navItemsById_ es un diccionario que contiene todas las vistas usando su identificador como clave (como prefijo se usa "se-" para las secciones y "pa-" para las páginas). Es de destacar que siempre existe una vista fantasma con identificador 0 que es el padre del resto.
- _navItemSelected_ almacena el identificador único de la vista que se está editando.
- _containedViewsById_ es un diccionario que contiene todas las vistas contenidas usando su identificador como clave (se usa "cv-" como prefijo para distinguirse de las demás vistas). Es importante destacar que, como todas las vistas contenidas están al mismo nivel), el objeto `parent` de cada una hace referencia a las `EditorBox` y marca concreta desde las que se enlaza. En el ejemplo se ve claramente.
- _containedViewSelected_ almacena el identificador único de la vista contenida que se está editando.
- _indexSelected_ almacena el identificador único de la vista contenida o vista que se está editando en el índice, es decir, la que se puede eliminar, crear páginas hijas/hermanas, etc.
- _toolbarsById_ es un diccionario con todas las barras de herramientas de los `EditorBox`, usando como clave el identificador del `EditorBox` correspondiente. Las siguientes propiedades son especialmente relevantes:
 - _controls_: contiene la definición de los botones de la barra de herramientas tal y como se especifique en el plugin. Además, aparecen una serie de botones de manera automática, como pueden ser los controles de altura y anchura cuando el `EditorBox` está dentro de un `SortableContainer` o una caja de texto para especificar el alias.
 - _config_: almacena la configuración del plugin.
 - _state_: almacena el estado del plugin. Los [plugins enriquecidos](https://github.com/ging/ediphy/wiki/RichPlugins) tienen un objeto `__marks` dentro de su estado donde almacenan las marcas.

## Mejoras futuras
Eliminar las propiedades del estado que ya no se usen o que sean redundantes