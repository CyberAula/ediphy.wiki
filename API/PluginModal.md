
Some plugins are too complex to be configured fro the toolbar. Instead, it is more convenient to customize them from a popup window.
This is the case of the advanced plugins. These have an additional field in the **`getConfig`** function that is called **`needsConfigModal`**, which should be set to `true`*[]:

In order to define the interface of the popup window, you can use the following method:

#### getConfigTemplate(id, state, updateState, props)
It works similarly to the **`getRenderTemplate`** method. It receives the following values as arguments:
* **`id`**: Identifier of the box that holds the instance of the plugin.
* **`state`**: Current state of the box.
* **`updateState`**: Function for editing the instance's state.
* **`props`**: Additional props that allow, for instance, accessing the content library to retrieve new content.

This function returns an obect with two keys:

* **`component`**: React Component that renders the configuration controls needed to customize the plugin.
* **`n_steps`**: Number of steps that take place within this configuration process.

