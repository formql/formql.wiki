### Overview
The layout directive handles the rendering of the grid system using the [CSS grid specification](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Grid_Layout),  this is the definition of columns and rows on every part of the form. This directive is being used in pages and sections, both can have a header, body and footer, and they all rely on the definition given in the configuration.

### CSS grid areas
The layout directive uses [CSS grid areas](https://developer.mozilla.org/en-US/docs/Web/CSS/grid-template-areas) to define the number of columns and rows that should be displayed in any given page or section.
There are four parameters used by the directive:
* **gridTemplateColumns** (`string`): the [grid-template-columns](https://developer.mozilla.org/en-US/docs/Web/CSS/grid-template-columns) parameter as specified in the CSS grid specification. e.g. "100px 100px" defines the widths of a CSS grid with two columns.
* **gridTemplateRows** (`string`): the [grid-template-rows](https://developer.mozilla.org/en-US/docs/Web/CSS/grid-template-rows) parameter as specified in the CSS grid specification. e.g. "50px 50px" defines the height of a CSS grid with two rows.
* **gridTemplateAreas** (`string`): the [grid-template-areas](https://developer.mozilla.org/en-US/docs/Web/CSS/grid-template-areas) parameter as specified in the CSS grid specification. e.g. "topleft topright" "bottomleft bottomright" defines a grid with 4 areas.
* **style** (`any` - JSON object): [ngStyle](https://angular.io/api/common/NgStyle) object to be passed to the container that uses the directive.

### Example 1 - CSS grid areas example in CodePen
See an example of a CSS grid with 4 cells definition [in this Codepen](https://codepen.io/jstoppa/pen/xezdZJ)

### Example 2 - Configuring the template in a FormQL Page
In the following example, the body of a page in FornQL is configured to show 4 cells

1. In the page editor, the template parameters are defined as explained in this article 
![FormQL Editor Layout - Page](https://formql.io/assets/formql-editor-layout-directive-1.png)
2. FormQL shows the page with 4 cells
![FormQL Editor Layout - Page](https://formql.io/assets/formql-editor-layout-directive-2.png)
3. Pages in FormQL hold sections so they can be dragged and dropped into the page
![FormQL Editor Layout - Page](https://formql.io/assets/formql-editor-directive-layout-page.gif)

### Example 3 - Configuring the template in a FormQL Section
In the following example, the body and header of a section in FornQL is configured to show 1 cell in the header and 4 cells in the body
1. In the section editor, the template parameters are defined as explained in this article
![FormQL Editor Layout - Section](https://formql.io/assets/formql-editor-layout-directive-section-1.png)
2. FormQL shows the section with 1 cell in the header and 4 cells in the body
![FormQL Editor Layout - Section](https://formql.io/assets/formql-editor-layout-directive-section-2.png)
3. Sections in FormQL hold components so they can be dragged and dropped into the section
![FormQL Editor Layout - Section](https://formql.io/assets/formql-editor-directive-layout-section.gif)