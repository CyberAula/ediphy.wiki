## Structure preparation for the viewer
Sometimes, the way that we want the plugin to be displayed to the author of the content differs from the one that we want to show to the final user. Thus, we can define an additional file ```plugins/<NameOfThePlugin>/visor/<NameOfThePlugin>``` in which we specify what the content should look like for the final user.


```
export function <NameOfThePlugin>(base){
  return{
    init: function(){
    },
    getRenderTemplate: function(state, props){
    },

  }
}
```