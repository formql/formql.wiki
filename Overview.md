## Overview

FormQL is a framework for building dynamic forms in Angular. The name comes from the paradigm behind GraphQL, cherry pick the data that your form needs by defining the binding property or schema of each field in the form.

The idea behind the framework is to make it easier for users to create forms by using the FormQL Editor without having to write a line of code but still allow developers to extend it when the required functionality goes beyond the components available in the framework.

## Architecture
![FormQL architecture](https://formql.io/assets/formql-architecture.png)
* **[[Layout|Layouts]]**: This is a component that defines the main structure of the form, tag <form /> is implemented here. A layout can contain one or more pages. See [[Layouts|Layouts]] for more info or [[Creating custom layouts|Creating custom layouts]] if you need to create a bespoke layout.
* **[[Page|Pages]]**: The page is a [FormGroup](https://angular.io/api/forms/FormGroup) object that contains the list sections in the form. In a multi-page form, there can be more than one page. See [[Pages|Pages]] for more info.
* **[[Section|Sections]]**: Defines a specific section or card in the form. A section is a [FormGroup](https://angular.io/api/forms/FormGroup) object that can contain one or more components. See [[Sections|Sections]] for more info.
* **[[Components|Components]]**: These are components that comes with the framework, they represent the main functionality of a form: textbox, datepicker, textarea, radio button, checkbox, label and buttons. FormQL comes with a set of [[Bundles|Bundles]] for each design system such as Material Design and Bootstrap. See [[Components|Components]] for more info or [[Creating custom components|Creating custom components]] if you need to create a bespoke one.
* **Validators**: These are Angular [validators](https://angular.io/api/forms/Validators) that are implemented using FormQL Rules. See [[Rules|Rules]] for more details



