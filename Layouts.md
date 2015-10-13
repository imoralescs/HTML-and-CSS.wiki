#Layouts

## Fixed-Width Layouts

Fixed-width layouts are static. Based on some data about your audience’s resolution you design for an optimum width.

## Fluid Layout

Honor the proportion of the design by creating percentage-based grid, instead of fixed-width, pixel-based grid.

      <div class="span-1"></div>
      <div class="span-2"></div>
      <div class="span-3"></div>

      .span-1 {
        height: 200px;
        background-color: teal;
        width: 30%;
        display: inline-block;
      }

      .span-2 {
        height: 200px;
        background-color: silver;
        width: 30%;
        display: inline-block;
      }

      .span-3 {
        height: 200px;
        background-color: green;
        width: 30%;
        display: inline-block;
      }

The math behind is **Target / Content = %**

## Elastic Layout

Elastic layouts are similar to fluid layouts with one important difference. The measurements in elastic layouts are relative to some internal part of the design, usually the font-size of the main copy.

## Hybrid Layouts

As the name implies hybrid layouts are a mix of fixed, fluid, and elastic design elements.