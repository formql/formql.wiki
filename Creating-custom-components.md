## Overview
FormQL loads the fields in the form programmatically using the [Dynamic Component Loader](https://angular.io/guide/dynamic-component-loader) technique, this gives the ability to create your own components and add bespoke functionality to your form. This article explains the steps to create your own custom components and add them to the form using the editor.

## ControlValueAccessor
Creating a new component in FormQL is nothing different than implementing the [ControlValueAccessor](https://angular.io/api/forms/ControlValueAccessor#description) in a Reactive Form with a few extra steps depending on the properties we want the component to have. 

The properties used by FormQL are:
* **componentName** (`string` - required): static property with the name of the component, this is the name used by FormQL to identify the component. 
```TypeScript
export class MyComponent implements ControlValueAccessor {
    static componentName = 'MyComponent';
    // ...
```
The component can implement any existing Angular validator or a bespoke validator. T
* **formQLComponent** (`boolean` - required): static property used by FormQL to differentiate the component from any other one that can be loaded programmatically.
```TypeScript
export class MyComponent implements ControlValueAccessor {
    static componentName = 'MyComponent';
    static formQLComponent = true;
    // ...
```
* **@Input field** (`FormComponent<T>` - required): input object that passes the properties of the component. FormComponent is an interface exposed by the @formql/core package
```TypeScript
export class MyComponent implements ControlValueAccessor {
    static componentName = 'MyComponent';
    static formQLComponent = true;

    @Input() field: FormComponent<string>;
    // ...
```
* **@Input formControl** (`FormControl` - required): input object that passes the [FormControl](https://angular.io/api/forms/FormControl) assigned to the component. FormComponent is an interface exposed by the @formql/core package
```TypeScript
export class MyComponent implements ControlValueAccessor {
    static componentName = 'MyComponent';
    static formQLComponent = true;

    @Input() field: FormComponent<string>;
    @Input() formControl: FormControl;
    // ...
```

* **validators** (`Array<FormValidator>` - optional): static array with the list of [validators](https://angular.io/api/forms/Validators) the component supports. FormValidator is an interface exposed by the @formql/core package and it's defined as follows:
```TypeScript
export interface FormValidator {
    name: string;
    key: string;
    validator: ValidatorFn;
    parameters: any;
}
```
The component can implement any of the [existing validators](https://angular.io/api/forms/Validators#static-methods) or implement its own [custom ones](https://angular.io/guide/form-validation#custom-validators). Below is an example of a component implementing the required validator.
```TypeScript
export class MyComponent implements ControlValueAccessor {
    static componentName = 'MyComponent';
    static formQLComponent = true;
    static validators = [
        <FormValidator>{
            name: 'Required',
            validator: Validators.required,
            key: 'required'
        }
    ];
    // ...
```
* **actions** (`Array<FormAction>` - optional): static array with the list of actions the component can perform. FormAction is an interface exposed by the @formql/core package and it's defined as follows:
```TypeScript
export interface FormAction {
    key: FormActionType;
    customkey: string;
    parameters: any;
}
```