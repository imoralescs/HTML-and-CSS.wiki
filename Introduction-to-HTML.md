# Introduction to HTML

## Elements

Is composed of a beginning tag, an ending tag, and the content between the tag.

      <div>Content to display.</div>

## Element Attributes

Is a name = "value" pair in which name is unique within tag and value is always enclose within either single quotes or double quotes.

      <div id="main">Content to display.</div>

### Boolean Attributes

Mean that mere presence of the attribute indicate that option is set.

      <input type="checkbox" checked/>

###Expando Attributes

Are attribute that you define, any time you want to attach data to an HTML tag, you create a attribute name of choice.

       "data-" name
        Example: data-customer='123'

## Basic HTML Structure

      <!DOCTYPE html>
      <html>
       <head>
        <meta charset="utf-8"/>
        <title>Title Here</title>
       </head>
       <body>
        Content Here
       </body>
      </html>

## Sectioning Content In HTML5

The idea that how your document is structured and what tags you use should convey meaning to user agents. 

**DIV** - The <div> element is the most general purpose element. It has no special meaning. It’s purpose is to group content that is not semantically related. Because it is essentially meaningless to screen readers, it should be sparingly used.

The <div> element, therefore, is mainly used to group content for targeting with CSS. For example, as a styling container for other elements.

      <div class="modal-container">
        <section class="modal">
          <h1>Modal Title</h1>
          <p>Text goes here</p>
        </section>
      </div>

**SECTION** - The <section> element is slightly more specific that a <div>. It is applied to a generic section of content that can be grouped together in a semantically meaningful way. 

Because the contents of a <section> are meaningful when grouped together, they should have a “theme”. A <section>’s “theme” should be defined by including a heading element within the element, often immediately after the opening tag. 

      <section class="newsletter">
        <h1>Subscribe to the Newsletter</h1>
        <form> <!-- ... --> </form>
      </section>

**ARTICLE** - The <article> element is even more specific than a <section>. It is also applied to a section of content that is semantically related, and should also have a heading. However, this section of content should additionally be “self-contained”. This means that the contents of an <article> should be able to be isolated from the rest of the page and still be meaningful. 

      <article class="post">
        <h1>Article Title</h1>
        <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit...</p>
        <p>Quae similitudo in genere etiam humano apparet. Est, ut dicis, inquam...</p>
      </article>

### DIV Or Section Or Article?

If the content within the element is not semantically related, then use a <div>. If the semantically related content is also able to be self-contained, then use an <article>. Otherwise, use a <section>. 