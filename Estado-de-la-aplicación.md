## Introduction
One of the main features of redux is the inmuttability, to say, when an object want to be changed, it is not assigned to the new value that is wanted otherwise it is recreated again with the updated value (object doesn't mutates). The advantage of this is that we can know if the object has mutated recently (comparing the reference instead of the value, and the deeper is the object, the bigger the difference is) and if there is a graphic library that is able to repaint efficiently the interface(like in React case), it can be appreciated an increase of the application performance.

To change the state, you will mainly use the function [`Object.assign`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/assign) and the notation spread ([`...`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_operator)), both charactericts are defined in the versions 6 and 7 of Ecmascript, that why they aren't still supported by all browsers and they need to use transpilers functions to ensure compatibility. Nevertheless, it can't be used in all necessary cases and there are sometimes that what is done directly is to assign the new object to the portion of state desired (i.e., if you want to reorded an index array).

To know exactly how these two features work, better check the docs, but mainly they mix both objects and return a new one, in the case of `Object.assign`, the first parameter is an empty object (it is returned and filled with the function result), the second is the original object (the correspondant state part) and the third is an object with the second property that wants to be changed and its new values. In case of a spread notation, it is used to tell that properties should be copied and added to a new object (generally it is used to add elements to an array). Nevertheles, you can see fast in case of deleting an array, the easiest is to return a new name filtering the unwanted element.

Also, after the design guides of Redux, it is recommended not to treat the state as a gigantic tree of objects but more as a database, where you can know the ids of elements somewhere from one place or another. This has been shown to be comfortable sometimes, i.e. it is very easy to know how many `EditorBox` there is in a view in a certain moment, go through them or tell the parentship relationships between them, because that the identifiers are stored of the `EditorBox` children and there is a dictionary of them to access to its data.

## Description
These are the elements of the state and after, a brief descriptions of the most relevant elements.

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
- Everything here is in the object _present_ because when the application is being executed, in reality the it is saved the actual state, the past, the future and the actions history, to undo and redo them.
- _globalConfig_ is a dictionary that has the global proyect configuration. In the section [Configuración Global](https://github.com/ging/ediphy/wiki/GlobalConfig) every of the properties are explained.
- _boxesById_ is a dictionary that contains every `EditorBox` using its identifier as key. It can be appreciated that every of the has a lot of information:
 -_id_: tells if it is a `EditorBox`, the identifier begins with "bo-", if it is a `EditorBoxSortable`, begins with "bs-".
 - _parent_: parent identifier. It can be either a view (page or sections) or another `EditorBox`.
 - _container: container identifier. If it is a child of a `EditorBox`, it will be store inside a `SortableContainer`, and this property will store the identifier of itself (this `SortableContainer` and probably other will appear as `EditorBox` children).
 - _children_: array with children identifiers (refering to `SortableContainer`, and not to `EditorBox`),
 - _sortableContainers_: dictionary that contains the definition of every `SortableContainer` children of the actual `EditorBox`. These have an ids array (this time `EditorBox`), height and distribution of columns and rows of the `SortableContainer`.
 - _content_: JSON that discraves the HTML of the plugin template.
 - _text_: variable that saves the exact output of CKEditor to restore it when editing again. It is only used if the plugin has activated text edition.
 - _draggable_: boolean that tells if you can drag inside its container.
 - _resizable_: boolean that tells if you can modify its size manually.
 - _col_: column number taht is inside its `SortableContainer`.
 - _row_: row number that is inside its `SortableContainer`
 - _position_: Dictionary that includes information about the position of a `EditorBox`. Precisely:
    - _x_: Position **x**.
    - _y_: Position **y**.
    - _type_: Can be a floating box (`absolute`) or ordered (`relative`)
- _boxSelected_: stores the identifier of the `EditorBox` selecting or -1 if none
- _boxes_ it is an array where al `EditorBox` identifiers are inside a course.
- _navItemsIds_ it is an array where all identfiers of every views (page and sections) are.
- _navItemsById_ it is a dictionary that contains all views using its identifier as key (as prefix "se-" for sections and "pa-" for pages). Also, there is always a ghost view with a 0 identifier that is the parent of every single view.
- _navItemSelected_ stores the unique identifier of the view that is being edited
- _containedViewsById_ it is a dictionary that contains every contained view using its identifier as key (it is used "cv-" as prefix to distinguish from the others). It is important to tell that, because all the views are at the same level, the object `parent` of every of them references the `EditorBox` and tells the concrete place where it is linked. In the example is clearly understood.
- _containedViewSelected_ stores the unique identifier of the contained view that is being edited
- _indexSelected_ stores the unique identifier of the contained view or view that is being edited in the index, in other words, the one that can be deleted, create pages, etc.
- _toolbarsById_ it is a dictionary with every toolbar of the `EditorBox`, using as an identifier key of the correspondant `EditorBox`. The following properties are specially relevant:
 - _controls_: contains the buttons defition of the toolbar the way is specified in the plugin. Also, a series of buttons appear automatically, like the height buttons and width when `EditorBox` is inside a `SortableContainer` or a textbox to specify the alias.
 - _config_: stores plugin configuration.
 - _state_: store plugin state. The [rich plugins](https://github.com/ging/ediphy/wiki/RichPlugins) have an object `__marks` inside its state where they store the marks

## Future improvement
Delete properties of a state that are not used or are redundant