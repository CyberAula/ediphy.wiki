## Introduction
React is a Javascript library for creating web user interfaces that was developed by Facebook. It is used by many companies such as AirBnb, BBC, DailyMotion, Fotocasa, IMDb... along with Facebook itself and Instagram or Whatsapp Web. It can be thought of as the V in MVC (Model-View-Controller).

## Key concepts
- **Declarative**: the interfaces are bound to the data in a way that if the data changes so does the view, in an automatic way.
- **Component-based**: a React app is made of reusable components with a series of properties that make it really easy to modularize and test the code.
- **Virtual DOM**: since all the components are coded in JS, a copy of the DOM tree can be stored in memory, what we call the Virtual DOM. Every time something changes, a new Virtual DOM is generated and the interface is updated. A series of efficient algorithms are used to compare the DOM with the new Virtual DOM in order to make only the necessary changes to the interface.

## Description
In order to create a component, one must extend the *React.Component* object. The component must implement the *render* method which will return the interface's JSX code. Additionally, it can have its own state, inherited properties from its ancestor (*props*) and a series of methods that regulate its life-cycle.

Moreover, one of the advantages of using React is the fact that is solves most of the browser compatibility issues. For instance, the event system is programmed in such a way that every time an event is fired, it is wrapped in a `SyntheticEvent` giving access to the most used event properties (cancel, stop the propagation...) and to the the native event if by some chance the developer needed it.

Below is a list of some of the most common React methods and properties:

- **render**: This method generates the component's interface. The most common way of declaring the interface is by using JSX. JSX is a syntax that was specifically designed for this purpose, which has an XML format and creates the illusion that one is directly writing HTML, adding the possiblilty to intercalate Javascript code within the "HTML".

 A key difference with HTML is that, although attributes are also added with the symbol _=_, their value is a JS object, so it must be encapsulated in curly brackets (unless it's text, which can be put between ""). If these attributes are declared in a native HTML element, they will be interpreted as HTML attributes (with a few gotchas); if they are delclared in a React component, they will be interpreted as props.

 One of the JSX gotchas relative to inline CSS rules is the fact that the syntax does not allow names with hyphens. Instead, these attributes must be written in camel case. For instance, `background-color` would be `backgroundColor`. This also applies to HTML events: `onclick` is now `onClick`. Another gotcha is the definition of CSS classes. In pure HTML one would write `class="mystyle"`, but in JSX it would be `className="mystyle"`.


- **this.props**: it contains the props that the ancestor component has passed to the current one. Props can be anything (objects, strings, functions) and are read-only. 

- **this.state**: contains the component's state. In order to modify it, one can call *setState*, which receives an obect and merges the given properties with the existing ones, causing a repainting of the interface. 
- **this.refs**: contains the interface elements that have a *ref* attribute, although it is empty until the interface ispainted. It is useful for using external libraries that are not maee for/with React.
- **componentWillMount**: in React, creating/destroying a component is called _mount_/_unmount_. This method is only alled once, before the component mounts and renders for the first time. 
- **componentDidMount**: it is also called only once, right after painting the component for the first time. It is ofteb used to communicate with external libraries.
- **componentWillReceiveProps**: this method is invoked when the component is receiving props (not necessarily different from the previous ones). Having both the new props and the current ones allows to odify the state before repainting the component.
- **shouldComponentUpdate**: its main function is avoiding a repainting if it is not necessary. It is called before repainting the component every time the props or the state change. It returns a boolean which indicates whether the component should be repainted or not. If it is false, **render**, **componentWillUpdate** and **componentDidUpdate** will not be called.
- **componentWillUpdate**: it is called right before painting the component, it has access to the current and next props and state, in case some action needs to be taken at this point, but the state can not be updated from this method. It is not called in the initial painting.
- **componentDidUpdate**: it is invoked right after painting the component (except for the first time). It receives previous props and state as parameters and it also has access to the current ones, making it possible to alter the DOM using this information since the component is already rendered and up-to-date at this point.
- **componentWillUnMount**: called right before destroying a component. It is useful to remove references to external libraries, stopping timeouts or removing event listeners. 
