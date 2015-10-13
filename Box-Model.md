# Box Model

All element on you page, is consider to be a rectangular box. The physical properties of rectangular box is margin, border, padding and content width and height.

## Two basic way to display element is:

**Block Element**

A block element is an element that has no width is set, will expand naturally to fill its parent container. Can have margins and/or padding, if no height is set, will expand naturally to fit its child elements (assuming they are not floated or positioned) By default, will be placed below previous elements in the markup (assuming no floats or positioning on surrounding elements) and ignores the vertical-align property.

Examples of Block Elements: 

      <p>, <div>, <form>, <header>, <nav>, <ul>, <li>, and <h1>.

**Inline Element**

An inline element has, flows along with text content, thus, will not clear previous content to drop to the next line like block elements. Is subject to white-space settings in CSS, will ignore top and bottom margin settings, but will apply left and right margins, and any padding, will ignore the width and height properties, if floated left or right, will automatically become a block-level element, subject to all block characteristics, is subject to the vertical-align property.

Examples of Inline Elements:

      <a>, <span>, <b>, <em>, <i>, <cite>, <mark>, and <code>.

## Box Sizing

Is a CSS property is a width of 200px really mean a rendered width of 200px. The box model combine several CSS properties:

      padding + border + width = actual rendered width

      padding + border + height = actual rendered height

Example:

      boxModel math =

        width: 100px;
        height: 100px;
        padding: 10px;
        border: 10px;

      browser will expand box size to 140px

      boxSizing math = 

        width: 100px;
        height: 100px;
        padding: 10px;
        border: 10px;

      browser will reduce the content size, to fix width and height to 100px.


