## Introduction
Redux is a predictable state container for JavaScript apps. It helps you write applications that behave consistently, run in different environments (client, server, and native), and are easy to test. On top of that, it provides a great developer experience, such as live code editing combined with a time traveling debugger. You can use Redux together with React, or with any other view library. It is tiny (2kB, including dependencies).

## Key ideas
Redux is another turn of the screw around the pillars of [Flux](https://github.com/facebook/flux), but it avoids its complexity by extracting key ideas from [Elm](http://elm-lang.org/). Its fundamental concepts could be stated in the following way:
- The whole state of the application is kept in a tree at a single store. 
- The only way to change the state is by emitting an action, which is a JS object describing what is happening.
- In order to specify the actions that change the state, pure reducer functions need to be written (reducers).

If compared to Flux, hay una diferencia muy importante y es que Redux ni tiene un Dispatcher ni soporta varios almacenes. Por contra, hay un único almacén con una única función reductora raíz. Al tiempo que la aplicación crece, en vez de ir añadiendo almacenes, lo recomendable es dividir el reductor raíz en reductores más pequeños que operen independientemente unos de otros en distintas partes del estado. Se puede comparar con React en el sentido de que hay un componente padre formado por muchos componentes hijos pequeños.

Esta arquitectura puede parecer demasiado compleja para aplicaciones pequeñas, pero lo bueno de este patrón es su habilidad para escalar y al mismo tiempo permite herramientas de desarrollo muy potentes ya que se puede detectar cada mutación del estado, su causa y sus consecuencias.

## Esquema
Toda la arquitectura de Redux gira en torno a un almacén ("store" en inglés) que contiene el estado de la aplicación, el reductor raíz y una serie de métodos de los cuales sólo nos interesa *dispatch* (despachar en castellano) ya que el resto son para uso avanzado y no han sido necesarios a lo largo del desarrollo. Es precisamente este método *dispatch* el que recibe una acción (en nuestro caso concreto, una función que devuelve una acción, es lo que se llaman _generadores de acciones_ y es la práctica recomendada por la documentación) y se la pasa al reductor raíz para que la distribuya entre sus hijos y reaccionen en consecuencia, generando un estado nuevo.

Además, se hace una distinción entre componentes "tontos" y "listos". Los componentes "tontos" son aquellos que simplemente generan una vista en función del estado que reciben, sin preocuparse por nada más. Los componentes "listos" son aquellos que tienen acceso al almacén y por tanto pueden acceder al estado y despachar acciones, con lo que suelen actuar como contenedores de componentes "tontos".

Como se ve, esta arquitectura hace que la integración con React sea muy sencilla debido al mecanismo de *props* (propiedades) que tiene implementado, ya que desde un componente "listo" se pueden pasar a los componentes hijos "tontos" sólo las partes del estado que sean relevantes. Cuando se desea que un componente "tonto" despache una acción como consecuencia de una interacción (como pulsar un botón), la forma de proceder es que el ancestro "listo" más cercano implemente un método que despache esa acción y vaya pasando como propiedad de hijo en hijo ese método.

## Mejoras futuras
Si procediera, crear más componentes "listos" (ahora sólo existe uno) para desacoplar un poco el comportamiento de los componentes y reducir su complejidad.