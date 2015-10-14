# Floating Elements and Layouts

A block element, which is set CSS property float with the value left or right, located floating element as follows: It detaches from its current location (current location - is a place that would occupy a block element, if it was not floating) and is vertically (upper limit of the floating element is aligned with the upper edge of the current line) and horizontally (depending on the properties of the float floating element will be attached as possible to the left or right edge of the parent element). The remaining contents, after the floating element located in the container flows around the floating member from the opposite side. The place he would occupy, if he was not floating, not fixed for him, and his place will be elements of the container, located after the floating element. It is also necessary to take into account the fact that the height of the floating unit does not affect the height of the block container in which it is placed.

There are four values the float property can be set to:

      .foo {
         float: left | right | inherit | none
       }
 
## Rules in float are:

** 1- A floated element is invisible to its parent.**

 a floated element does not exist to its parent element. If a parent element has only floated children within it, it will collapse as though it is empty. This is similar to how a parent element behaves when it has an element absolutely positioned within it.

      <div class="parent">
        <div class="child"></div>
      </div>

      .parent {
        position: relative;
        padding: 10px;
        border: 2px black dashed;
      }

      .child {
        float: left;
        background-color: teal;
        height: 100px;
        width: 100px;
      }

** 2 - A left/ right float element will try to be as close to the top and left or right of its parent element.**

This is the “optimal” position that a left/right floated element tries to achieve.

** 3 - Previously define element will push a float element down.**

Any sibling elements previously defined in the document will push the floated element down.

** 4 - A previously declared floated element will be given a more preferable position.**

** 5 - A floated element should not extend outside its parent element.**

## Methods of Canceling Flow

**clear** : With CSS property clear which is set to left (cancels flow around the left edge of the cell), right (cancels wrap from the right), or both (cancels wrap element simultaneously with the left and right edges). Depending on the situation, this feature can be applied directly to the block or to create an empty block div with property clear and relevant value. For example: <div style="clear:both"></div> - This unit does not flow around the floating element with the left and right edges.

**overflow** : With CSS properties overflow with a value of auto or hidden The principle is that the floating elements are placed in a container div which property is overflow But be careful with the property overflow and calculate the possible size of the floating elements.

**:after** : With :after This method consists of adding an invisible block which cancels wrap.

## Clearfix

      .clearfix::after {
        content:"";
        display:table;
        clear:both;
       }