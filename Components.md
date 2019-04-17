## Overview
Components in FormQL are the representation of an interaction with the user such an input field or an interactive graph. These components implement the [ControlValueAccessor](https://angular.io/api/forms/ControlValueAccessor) from [Reactive Forms](https://angular.io/guide/reactive-forms) to create a custom form control directive.

FormQL comes with a basic list of components but they can be extended by using the [[Bundles]] for specific design systems such as Bootstrap or Material Design. It is also possible to extend FormQL by creating your own custom components, see  [[Creating custom components|Creating custom components]] for more details.

## Component Editor
A component can be edited by clicking on the pencil icon that appears on the top of the component area when hovering over it
![Component Editor](https://formql.io/assets/formql-editor-component-editor.gif)

## Component Properties
There are a number of properties in the component editor as seen in the screenshot below
![Component Properties](https://formql.io/assets/formql-editor-component-editor-2.png)

* **Component Id**: component internal identifier, this is read only
* **Label**: label to show in the component, this can be used to display the label on an input field, a title for a graph or any other type of component
* **Component Name**: picklist with the list of components available, it will contain the components coming with FormQL, components from the Bundles if they are installed in the app and any other custom component created in the application that implements the FormQL signature (see [[Creating custom components|Creating custom components]] for more details)
* **Type**: this property is accessible from the component and can be used to specify a type of functionality (e.g. type in `FormQLInputComponent` is passed to the type property in the input tag `<input type="{value}">`)