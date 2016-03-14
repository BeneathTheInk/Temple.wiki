> This reference is structured so that it can be read from top to bottom. Later sections use ideas and syntax previously introduced. Familiarity with JavaScript, HTML, and CSS is assumed.

First the basics: The Temple language has an HTML-like syntax that is very easy to learn and understand. JavaScript, CSS, and HTML can all be written in the same file, meaning that Temple files can be complete browser applications. The Temple compiler will bundle all of your Temple files together into a single JavaScript file, making it easy to distribute and consume.

Temple files are structured by specific root HTML nodes, detailed below. If the Temple compiler encounters anything in the root that is not one of these nodes, it will fail to parse.

## Scripts

Script tags allow arbitrary JavaScript to be executed inline. This code will run immediately when the file is loaded in the browser.

```html
<script>
  console.log("This is JavaScript!");
</script>
```

Remote script tags can also be loaded. These scripts do not execute immediately, and instead will run after the scripts have been downloaded.

```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/lodash.js/4.6.1/lodash.js"></script>
```

## Templates

Templates define blocks of dynamic DOM to be rendered. They are written in mostly HTML with some dynamic expressions that takes a bit of inspiration from [Nunjucks](https://mozilla.github.io/nunjucks/). It is designed to give a solid foundation for interface scaffolding without getting too much in the way, both visually and programmatically. This guide details the specifics of the language itself, but touches on other aspects of Temple, such as [the template API](#), [scope and context](#), and [reactivity](#).

Use the `<template>` tag to create a Template. Give it a unique name to easily identify it later.

```html
<template name="best-template-ever">
  This is a Template!
</template>
```

You can define as many templates as you'd like in the root of the file.

```html
<template name="first-template">
  My first template.
</template>

<template name="second-template">
  My second template.
</template>

<template name="third-template">
  My third template.
</template>
```

Scripts can get access to the template object via the global variable `Template`. The template will be attached to this object via its name. For more details on what can be done with the object, see the [template API docs](#).

```html
<template name="best-template-ever">
  This is a Template!
</template>

<script>
  Template["best-template-ever"].paint("body");
</script>
```

### Basic HTML

Templates are mostly comprised of normal HTML. These get translated directly into DOM nodes, attributes and all.

```html
<template name="deep-html">
  <main id="content">
    <div class="page-header">
      <h1 id="deep-yo">Deep Yo</h1>
    </div>
  </main>
</template>
```

Unlike standard HTML however, all elements must have a closing tag or be self closing. The below example is taken from the [Bootstrap docs](http://v4-alpha.getbootstrap.com/components/forms/#stacked). Notice that even the `<input>` tags have closing slashes.

```html
<template name="bs-demo-inputs-stacked">
  <div class="c-inputs-stacked">
    <label class="c-input c-radio">
      <input id="radioStacked1" name="radio-stacked" type="radio" />
      <span class="c-indicator"></span>
      Toggle this custom radio
    </label>
    <label class="c-input c-radio">
      <input id="radioStacked2" name="radio-stacked" type="radio" />
      <span class="c-indicator"></span>
      Or toggle this other custom radio
    </label>
  </div>
</template>
```

### Interpolators and Expressions

You can print information through DOM text nodes using interpolators. The variables used inside of interpolators are resolved using [scope](#).

```html
<template name="hello">
  Hello {{ name }}!
</template>

<script>
  Template.hello.paint("body", {
    name: "World"
  });
</script>
```

Interpolators can also be used in HTML attributes.

```html
<template name="boring-list-item">
  <div class="list-item {{ activeClass }}"></div>
</template>
```

Interpolator expressions are very dynamic and accept a subset of JavaScript expressions. Essentially anything that can be done on a single line of JS can be done in an interpolator.

```html
<template name="fancy-expressions">
  Here is some maths: {{ (65 + a) / 0.345 }}
  And some string concatenation: {{ 'A fluffy' + " bunny" }}
  Define arrays: {{ [ 1, "two", three ] }}
  Even ternary operators: {{ true ? "always prints" : "ignored forever" }}
</template>
```

The parsing of these expressions is handled by [jsep](http://jsep.from.so/). Check out those docs for everything that is possible with expressions.

### Dynamic HTML Attributes

As stated above, HTML attributes are always interpreted as strings. Sometimes this is not ideal, especially when using [decorators](#) or [actions](#), so there is an alternative syntax to declaring attributes. To pass values in directly as they are, use braces instead of quotes around the attribute value.

```html
<template name="event-magic">
  <a href="#" onclick={magicOnClickHandler}></a>
</template>

<script>
  Template["event-magic"].paint("body", {
    magicOnClickHandler: function(e) {
      e.preventDefault();
      alert("Magic!");
    }
  });
</script>
```

Several values can be passed through by separating the expressions with commas. These will become individual arguments for decorators.

```html
<template name="magical-event-magic" use="actions">
  <a href="#" on-click={"magic-click", magicCount}></a>
</template>

<script>
  Template["magical-event-magic"].actions("magic-click", function(e, count) {
    e.original.preventDefault();
    alert(count + "x the Magic!");
  });

  Template["magical-event-magic"].paint("body", {
    magicCount: 10
  });
</script>
```

If there is no decorator declared with the attribute name, the value will be set either as an attribute or property on the element. This is determined through the value type as documented in the [Incremental DOM docs](http://google.github.io/incremental-dom/#rendering-dom/attributes-and-properties).

### Conditional Sections

Wrap nodes in `{% if %}` and `{% endif %}` to selectively show HTML depending on the result of the passed expression. Use an `{% else %}` section to show alternative HTML when the expression evaluates to `false`.

```html
<template name="user-navbar">
  {% if user %}
    Signed in as {{ user.name }}
    <a href="/signout">Sign Out</div>
  {% else %}
    <a href="/signin">Sign In</div>
  {% endif %}
</template>
```

Additional `{% else if %}` statements are also allowed. The first expression to evaluate to `true` is used, the rest are skipped.

```html
<template name="media-preview">
  {% if media.type === "image" %}
    <img src="{{ media.url }}" />
  {% else if media.type === "video" %}
    <video src="{{ media.url }}"></video>
  {% else if media.type === "audio" %}
    <audio src="{{ media.url }}"></audio>
  {% endif %}
</template>
```

### Each Sections

To repeat HTML for all items in a list, wrap nodes in `{% each %}` and `{% endeach %}` tags. You can iterate over anything with a ES5 compatible `.forEach()` method, which includes [`Temple.List`](#) values. Otherwise lodash's [`forEach()`](https://lodash.com/docs#forEach) method is used on the value, which means plain JavaScript objects can be iterated as well.

```html
<template class="chalkboard">
  {% each bart_punishment %}
    I WILL NOT WASTE CHALK
  {% endeach %}
</template>

<script>
  Template.chalkboard.paint("body", {
    bart_punishment: new Array(100).fill(true)
  });
</script>
```

Precede the `{% each %}` expression with a variable name and `in` to access the value at each iteration. `{% each %}` sections will render their contents in a new scope.

```html
<template class="bookshelf">
  {% each book in books %}
    <img src="{{ book.cover }}" class="cover" />   
    <span class="title">{{ book.title }}</span>
  {% endeach %}
</template>
```

The index or key of the value is also accessible by comma separating two variables in the expression.

```html
<template class="todolist">
  <ol>
    {% each index, todo in todos %}
      <li>{{ todo }} <a href="#" on-click={"remove-todo", todos, index}>remove</a></li>
    {% endeach %}
  </ol>
</template>
```

### With Section

A new template scope can be created from an expression value by wrapping HTML in `{% with %}` and `{% endwith %}` tags. Own properties of the value are accessible directly as variables and the value itself is set as the template `this` context.

```html
<template name="user-profile">
  {% with currentUser() %}
    <div class="user-profile">
      <img src="{{ profile_pic }}" class="profile-picture" />
      <span class="name">{{ name }}</span>
      <a href="mailto:{{ email }}" class="email">{{ email }}</a>
      <a href="#" on-click={"edit-profile",this}>Edit Profile</a>
    </div>
  {% endwith %}
</template>
```

### Set Section

Occasionally an expression needs to be reused many times through out a template. Use the `{% set %}` tag to create locally scoped variables.

```html
<template name="user-email-link">
  {% set email = user.getEmailAddress() %}
  <a href="mailto:{{ email }}">{{ email }}</a>
</template>
```

### Rendering Templates in Templates

## Styles

## Includes

## Comments