A CSS minifier of PostCSS, by PostCSS, for PostCSS

<!-- #toc -->
* [Minification Details](#minification-details)
  * [White Space](#white-space)
  * [Comment](#comment)
  * [Value](#value)
    * [`content` Property](#content-property)
    * [Font Family Quote](#font-family-quote)
    * [Leading Zeros in Number](#leading-zeros-in-number)
    * [Zero Value Unit](#zero-value-unit)
    * [Shortest Unit for Zero Value](#shortest-unit-for-zero-value)
    * [Decimal with Zeros](#decimal-with-zeros)
    * [Color](#color)
    * [URL Quote](#url-quote)
    * [Multiple Zeros](#multiple-zeros)
    * [Multiple Values](#multiple-values)
    * [Font Weight in Number](#font-weight-in-number)
  * [Shortest unit](#shortest-unit)
  * [Ruleset](#ruleset)
    * [Last Semicolon](#last-semicolon)
    * [Empty Ruleset](#empty-ruleset)
    * [Empty Selector](#empty-selector)
    * [Invalid Keyframe](#invalid-keyframe)
    * [Duplicate Selector](#duplicate-selector)
    * [Duplicate Declaration](#duplicate-declaration)
    * [Unnecessary Colon](#unnecessary-colon)
    * [Erroneous Property](#erroneous-property)
  * [At-Rule](#at-rule)
    * [Invalid `@import`](#invalid-import)
    * [Invalid `@charset`](#invalid-charset)
    * [Last Semicolon](#last-semicolon-1)
    * [Invalid `@font-face` Block](#invalid-font-face-block)
    * [Default `@font-face` Descriptor](#default-font-face-descriptor)
    * [Empty At-Rule Block](#empty-at-rule-block)
    * [URL in `@import`](#url-in-import)
    * [URL in `@namespace`](#url-in-namespace)
    * [`@keyframes` Animation Name](#keyframes-animation-name)

<!-- /toc -->

# Minification Details

Also see [`/test/` directory](https://github.com/hail2u/node-csswring/tree/master/test).

## White Space

Minify or remove white spaces as possible.

```css
.foo,
    .bar {
  display             :   block  ;
   }

.baz +  .qux {
  display: block !important;
  background-image: url( "baz.png"   );
}
```

becomes:

```css
.foo,.bar{display:block}.baz+.qux{display:block!important;background-image:url(baz.png)}
```

## Comment

Remove comments except `/*! ... */`.

```css
/* This comment will be removed. */
/*! This comment will NOT be removed. */
```

becomes:

```css
/*! This comment will NOT be removed. */
```

## Value

### `content` Property

Don't touch `content` property value.

```css
.foo::before {
  content: " Lorem  ipsum   dolor   sit  amet. ";
}
```

becomes:

```css
.foo::before{content:" Lorem  ipsum   dolor   sit  amet. "}
```

### Font Family Quote

Unquote `font-family` values as possible.

```css
.foo {
  font-family: "Helvetica Neue", "Arial", "Font 01", sans-serif;
}
```

becomes:

```css
.foo{font-family:Helvetica Neue,Arial,"Font 01",sans-serif}
```

### Leading Zeros in Number

Omit leading zeros in number.

```css
.foo {
  top: 00102px;
}
```

becomes:

```css
.foo {
  top: 102px;
}
```

### Zero Value Unit

Omit unit if value is 0.

```css
.foo {
  margin: 0px;
}
```

becomes:

```css
.foo{margin:0}
```

### Shortest Unit for Zero Value

Shorten unit if value is 0.

```css
.foo {
  transition-duration: 0ms;
}
```

becomes:

```css
.foo{transition-duration:0s}
```

### Decimal with Zeros

Omit leading and trailing zeros from decimal number.

```css
.foo {
  font-size: 01.8750em;
}
```

becomes:

```css
.foo{font-size:1.875em}
```

### Color

Convert colors to its shortest form.

```css
.foo {
  border-color: #f00;
  color: rgb(36, 36, 36);
  background-color: hsl(0, 0%, 93.5%);
  outline-color: rgba(0, 0, 0, 0);
}
```

becomes:

```css
.foo{border-color:red;color:#242424;background-color:#eee;outline-color:transparent}
```

### URL Quote

Unquote inside `url()` notation if possible. If not possible, keep original style of quotation mark.

```css
.foo {
  background-image: url("foo.png");
  list-style-image: url("/~john/foo.png");
  cursor: url('/~john/foo.cur');
}
```

becomes:

```css
.foo{background-image:url(foo.png);list-style-image:url("/~john/foo.png");cursor:url('/~john/foo.cur')}
```

### Multiple Zeros

Gather zeros into one zero.

```css
.foo {
  margin: 0 0 0 0;
}
```

becomes:

```css
.foo{margin:0}
```

### Multiple Values

Gather values as possible.

```css
.foo {
  margin: 1px 2px 3px 2px;
  padding: 1px 2px 1px 2px;
  border-color: #000 #000 #000 #000;
}
```

becomes:

```css
.foo{margin:1px 2px 3px;padding:1px 2px;border-color:#000}
```

### Font Weight in Number

Replace `normal` and `bold` in `font-weight` with `400` and `700`.

```css
.foo {
  font-weight: normal;
}

.bar {
  font-weight: bold;
}
```

becomes:

```css
.foo{font-weight:400}.bar{font-weight:700}
```

### Shortest unit

Convert to shorter unit if possible.

```css
.foo {
  pitch: 48000Hz;
  transform-duration: 1000ms;
  translate-function: rotate(100grad);
}
```

becomes:

```css
.foo{pitch:48kHz;transition-duration:1s;transition-timing-function:rotate(90deg)}
```

## Ruleset

### Last Semicolon

Omit semicolon of last declaration in ruleset.

```css
.foo {
  margin: 0;
  padding: 0;
}
```

becomes:

```css
.foo{margin:0;padding:0}
```

### Empty Ruleset

Remove empty ruleset.

```css
.foo {
}

.bar {
  display: block;
}
```

becomes:

```css
.bar{display:block}
```

### Empty Selector

Remove rulesets with empty selector.

```css
{
  display: block;
}

.foo {
  display: block;
}
```

becomes:

```css
.foo{display:block}
```

### Invalid Keyframe

Remove invalid keyframe selector.

```css
@keyframes foo {
  to {
    top: 100px;
  }

  bar, 50% {
    top: 50px;
  }

  -25% {
    top: 999px;
  }
}
```

becomes:

```css
@keyframes foo{to{top:100px}50%{top:50px}}
```

### Duplicate Selector

Remove duplicate selectors.

```css
.foo,
.bar,
.foo {
  display: block;
}
```

becomes:

```css
.bar,.foo{display:block}
```

### Duplicate Declaration

Remove duplicate declarations.

```css
.foo {
  color: rgb(255, 255, 255);
  color: #ffffff;
  color: rgba(255, 255, 255, 0);
}
```

becomes:

```css
.foo{color:#fff;color:rgba(255,255,255,0)}
```

### Unnecessary Colon

Remove unnecessary colon from some pseudo elements (`::before`, `::after`, `::first-line`, and `::first-letter`).

```css
.foo::before {
  color: black;
}
```

becomes:

```css
.foo:before{color:black}
```

### Erroneous Property

Remove a declaration that has erroneous property.

```css
.foo {
  --Custom: black;
  color: black;
  col!or: red;
}
```

becomes:

```css
.foo{--Custom:black;color:black}
```

## At-Rule

### Invalid `@import`

Remove all invalid `@import` rules.

```css
@import "foo.css";
@import "bar.css";

.baz {
  display: block
}

@import "qux.css";
```

becomes:

```css
@import"foo.css";@import"bar.css";.baz{display:block}
```

### Invalid `@charset`

Keep first valid `@charset` only, remove rest.

```css
@charset "UTF-8";

.foo {
  display: block;
}

@charset "UTF-8";

.bar {
  display: block;
}
```

becomes:

```css
@charset "UTF-8";.foo{display:block}.bar{display:block}
```

### Last Semicolon

Omit last semicolon of last declaration in at-rule block (such as `@font-face`).

```css
@font-face {
  font-family: "Foo";
  src: url("foo.woff") format("woff");
}
```

becomes:

```css
@font-face{font-family:Foo;src:url("foo.woff") format("woff")}
```

### Invalid `@font-face` Block

Remove `@font-face` block without required descriptors (both `src` and `font-family`).

```css
@font-face {
  font-family: "Foo";
  src: url("foo.woff") format("woff");
}

@font-face {
  font-family: "Bar";
  font-weight: 400;
}

@font-face {
  src: url("baz.woff") format("woff");
  font-weight: 400;
}
```

becomes:

```css
@font-face{font-family:Foo;src:url(foo.woff) format("woff")}
```

### Default `@font-face` Descriptor

Remove `@font-face` descriptor with default value.

```css
@font-face {
  font-family: "Foo";
  font-style: normal;
  font-weight: 400;
  src: url("foo.woff") format("woff");
}
```

becomes:

```css
@font-face{font-family:Foo;src:url(foo.woff) format("woff")}
```

### Empty At-Rule Block

Remove all empty at-rule block.

```css
.foo {
  display: block;
}

@media (min-width:99px) {
  .foo {}
}

@page :left {
}
```

becomes:

```css
.foo{display:block}
```

### URL in `@import`

Use quoted string instead of `url()` notation in `@import`.

```css
@import url("foo.css");
@import url(bar.css);
```

becomes:

```css
@import"foo.css";@import"bar.css"
```

### URL in `@namespace`

Use quoted string instead of `url()` notation in `@namespace`.

```css
@namespace url("foo.css");
@namespace bar url(bar.css);
```

becomes:

```css
@namespace"foo.css";@namespace bar"bar.css"
```

### `@keyframes` Animation Name

Unquote animation name in `@keyframes`.

```css
@keyframes "foo" {
  from {
    top: 0px;
  }

  to {
    top: 100px;
  }
}
```

becomes:

```css
@keyframes foo{from{top:0}to{top:100px}}
```
