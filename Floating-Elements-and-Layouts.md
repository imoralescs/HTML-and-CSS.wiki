# Floating Elements and Layouts

A block element, which is set CSS property float with the value left or right, located floating element as follows: It detaches from its current location (current location - is a place that would occupy a block element, if it was not floating) and is vertically (upper limit of the floating element is aligned with the upper edge of the current line) and horizontally (depending on the properties of the float floating element will be attached as possible to the left or right edge of the parent element). The remaining contents, after the floating element located in the container flows around the floating member from the opposite side. The place he would occupy, if he was not floating, not fixed for him, and his place will be elements of the container, located after the floating element. It is also necessary to take into account the fact that the height of the floating unit does not affect the height of the block container in which it is placed.
 
      <div class="header"></div>
      <div class="column-1"></div>
      <div class="column-2"></div>
      <div class="column-3"></div>
      <div class="footer"></div>

      .header {
        height: 100px;
        margin-left: 1%;
        margin-bottom: 10px;
        background: #0F83BB;
      }

      .column-1 {
        width: 23%;
        height: 500px;
        margin-left: 1%;
        background: #0F83BB;
        float: left;

        /* display:inline here, help for fixed the layout in IE browser.*/
       display: inline;
      }

      .column-2 {
        width: 50%;
        height: 500px;
        margin-left: 1%;
        background: #0F83BB;
        float: left;
      }

      .column-3 {
        width: 24%;
        height: 500px;
        margin-left: 1%;
        background: #0F83BB;
        float: left;
        margin-bottom:10px;
      }

      .footer {
        height: 50px;
        background: #0F83BB;
        margin-left: 1%;
        clear: both;
      }

## Methods of Canceling Flow

**Clear** : With CSS property clear which is set to left (cancels flow around the left edge of the cell), right (cancels wrap from the right), or both (cancels wrap element simultaneously with the left and right edges). Depending on the situation, this feature can be applied directly to the block or to create an empty block div with property clear and relevant value. For example: <div style="clear:both"></div> - This unit does not flow around the floating element with the left and right edges.

**Overflow** : With CSS properties overflow with a value of auto or hidden The principle is that the floating elements are placed in a container div which property is overflow But be careful with the property overflow and calculate the possible size of the floating elements.

**:after** : With :after This method consists of adding an invisible block which cancels wrap.