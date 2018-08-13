## Preparación del esqueleto para el visor
En ocasiones, la forma en la que queremos que se muestre el plugin al autor del contenido no coincide con la que queremos mostrar al usuario final. Por ello, se puede definir un fichero ```plugins/<NombreDelPlugin>/visor/<NombreDelPlugin>``` en el que se especifique cómo se debe mostrar el contenido creado por el plugin al usuario final.
```
export function <NombreDelPlugin>(base){
  return{
    init: function(){
    },
    getRenderTemplate: function(state, props){
    },

  }
}
```