# HTML Models Of Content (Style Guide)

HTML-elements before are divide by block-level elements (block elements) and inline-level elements (inline elements). Block elements "div, p, h1, h2, etc." are elements that have their own space in the document (rectangular area). Their main purpose is to layout a Web page at the block level. Line element (inline-level elements) are typically found inside block elements. They are treated as text elements, and thus displayed as plain text stream. Assignment of line items is counting on a web page at the row level. Now in HTML5 we have a more fine set of categories.

## Flow Content 

Flow content accounts for a very large number of HTML5 elements, they are typically encountered in the creation of HTML-document. Flow content should be in the cell body, as it determines the flow of its contents, which will be displayed in the workspace window or browser tab. More important to note that if the content is presented as a flow, it is not in any way affect the display element in the browser (user agent). Some examples include: a, button, command, dfn, footer, header, label, p, script, style and table.

## Metadata Content 

This is the content that sets up the presentation or behavior for the rest of the content. It can also be for content that sets up the relationship of the document with other documents. The majority of these elements are found in the head of the HTML document. It will include things like script tags, style tags and the title tag of pages. Some examples include:: base, link, meta, noscript, script, style, template, title.

## Embedded Content 

This includes any content that imports other resources into your document. Some examples are audio, canvas, embed, iframe, img, math, object, svg and video.

## Interactive Content 

This refers to any content that has some form of user interaction, and some of the more popular tags include a, button, input, select, audio and video. It’s good to know that audio and video are not always considered part of the interactive content, they only fall within this grouping when they have interactive controls enabled.

## Heading Content

Defines the header of a section, whether explicitly marked up using sectioning content elements (content that defines the scope of headings and footers), or implied by the heading content itself. This tags include the classic h1, h2, h3, h4, h5, and h6.

## Phrasing Content

This is the text of the document, as well as elements that mark up that text within paragraph level structures. Phrasing content is very similar to what used to be referred to as inline level elements from the HTML4 specifications. Some tags include abbr, del, dfn, i, label, mark, small, strong, textarea and wbr.

## Sectioning Content

As mentioned above, this defines the scope of headings and footers. Each sectioning content potentially has a heading and an outline. Tags include article, aside, nav and section.