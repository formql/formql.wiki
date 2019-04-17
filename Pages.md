## Overview
Pages are containers for sections in the form, they are loaded inside the layout specified in the [[form configuration|form configuration]]. 

### Page Editor
The page editor can be opened by clicking on the button below the FormQL logo
![Page Editor](https://formql.io/assets/formql-editor-page-editor.gif)

### Page Properties
The most important property of the page is the template configuration, these are a set of parameters that define the grid system within the page. The template uses the CSS property [grid-template-areas](https://developer.mozilla.org/en-US/docs/Web/CSS/grid-template-areas) in the [Grid Layout specification](https://www.w3.org/TR/css-grid-2/).
See [[Layout Directive|Layout Directive]] for mode details about configuring the page template

## Page Rules
Rules allows to hide or make pages read only based on a condition. See [[Rules|Rules]] for more details.<br>
NOTE: Rules are not implemented in pages and are due to be delivered in version 0.4.0