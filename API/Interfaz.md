This section details how to specify the interface that the content created by the plugin will have. The following function is in charge of this:

#### getRenderTemplate(state, props)
This is, together with **`getConfig`** , the only function that is mandatory. Depending on the state of the plugin (received as an argument), a different interface can be displayed.

```
getRenderTemplate: function (state) {
  return <img src={state.url}/>;
}
```




If the interface is simple, it can be directly defined in JSX code as the return value of the **`getRenderTemplate`** function, which is similar to the **`render`** React method.
If the interface is complex and requires the use of more advanced React methods, such as **`componentWillReceiveProps`**, **`componentDidUpdate`**,etc., it is recommended to define a component in a separate file and let **`getRenderTemplate`** render said component.

In the ***Viewer*** section, you can detail how to define the interface of the plugin for the viewer mode in Ediphy.