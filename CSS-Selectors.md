# CSS Selectors

**Universal Selector** - (*) Select every element on the page at once and applied the style we set.

**Element Selector** - Only use the element html tag as the selector.

**Descendant Selector** - Select an element that is a descendant of another element.

      <h1>Hello<span>Worlds</span>!</h3>

      h1 span {
       color: #1E4667;
      }

**Class Selector** - Select an element based on its class attribute.

      <div class="container"></div>

      .container {
       margin: 0 auto;
       width: 740px;
      }

**ID Selector** - Target an element based on id attribute, id are unique.

      #box {
       margin: 0 auto;
       width: 740px;
      }

**Group Selector** - CSS rules containing 2 or more comma separate selector.

      .square, .circle, .ellipse {
       width: 200px;
       height: 200px;
      }

**Combinator Selector** - Relationship between 2 or more selectors.

**- Child Selector** :+1:  Apply rule to the direct children of great selector. Descendant apply to all child, but this only to the direct child.

      .main > a {
       color: red;
      }

**- Sibling 'Adjacent' Selector** : Apply to the one that immediately follow the element.

      h2 + p {
       color: blue;
      }

**General Sibling Selector** - Target every specified sibling that follow an element.

      h2 ~ p {
       color: red;
      }

**Attribute Selector** - Target based on a given attribute or value.

      [class] {
       color: green;
      }

      input[type="text"] {
       color: blue;
      }

**Pseudo-Classes** - Provide a way for us to select elements “based on information that lies outside of the document tree or that cannot be expressed using the other simple selectors”.

**- Selection of information based on information that lies outside the document tree** : An example of this is the :visited pseudo-class

      a:visited {
       color: red;
      }

**- 