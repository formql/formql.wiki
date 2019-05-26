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

### Example 
```TypeScript
import { Component, Input, forwardRef, OnInit } from '@angular/core';
import { ControlValueAccessor, NG_VALUE_ACCESSOR, NG_VALIDATORS, Validators, FormControl } from '@angular/forms';
import { FormComponent } from '../models/form-component.model';
import { createNumberMask, createAutoCorrectedDatePipe } from 'text-mask-addons';
import { HelperService } from '../services/helper.service';
import { FormValidator } from '../models/rule.model';


@Component({
    selector: 'app-my-component',
    styleUrls: ['./app-my.component.scss'],
    template: `<div *ngIf="formControl!=null">
                    <label [attr.for]="field.componentId">{{field.label}}</label>
                    <div>
                        <input [id]="field.componentId" [type]="field.type"
                          [formControl]="formControl" [tabIndex]="field.tabIndex"
                          [attr.disabled]="formControl.disabled ? '' : null">
                    </div>
               </div>`,
    providers: [
        {
            provide: NG_VALUE_ACCESSOR,
            useExisting: forwardRef(() => FormQLInputComponent),
            multi: true
        },
        {
            provide: NG_VALIDATORS,
            useExisting: forwardRef(() => FormQLInputComponent),
            multi: true
        }]
})
export class FormQLInputComponent implements ControlValueAccessor {
    static componentName = 'FormQLInputComponent';
    static formQLComponent = true;
    static validators = [
        <FormValidator>{
            name: 'Required',
            validator: Validators.required,
            key: 'required'
        }
    ];

    @Input() field: FormComponent<any>;
    @Input() formControl: FormControl;

    private _value: string;
    private _propagateChange = (_: any) => { };

    get value(): any {
        return this._value;
    }

    set value(value: any) {
        this._value = value;
        this._propagateChange(this._value);
    }

    writeValue(value: string): void {
        if (value)
            this._value = value;
    }

    registerOnChange(fn: any): void {
        this._propagateChange = fn;
    }

    registerOnTouched(fn: any): void { }
}
```


