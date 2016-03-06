> This reference is structured so that it can be read from top to bottom. Later sections use ideas and syntax previously introduced. Familiarity with JavaScript, HTML, and CSS is assumed.

First the basics: The Temple language has an HTML-like syntax, allowing several web languages to be included together. Javascript, CSS, and HTML templates can all be written in the same file, meaning that Temple files can be complete browser applications. The Temple compiler will bundle all of your Temple files together into a single JavaScript file, making it easy to distribute and consume.

Temple files are structured by specific root HTML nodes, detailed below. If the Temple compiler encounters anything in the root that is not one of these nodes, it will fail to parse.

## Scripts

## Styles

## Templates

### Basic HTML

### Interpolators and Basic JS Expressions

### Dynamic HTML Attributes

### Conditional Sections (If, Each)

### Scope Modification (With, Set)

### Render Other Templates

## Include Other Temple Files

## Comments