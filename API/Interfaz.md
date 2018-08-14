#### getRenderTemplate(state, props)
Esta es, junto con **`getConfig`** la otra única función obligatoria (excepto si se configura para que necesite texto, que la genera automáticamente si no existiera).
En función del estado del plugin (recibido como parámetro), se puede devolver una interfaz u otra.
```
getRenderTemplate: function (state) {
  return <img src={state.url}/>;
}
```
