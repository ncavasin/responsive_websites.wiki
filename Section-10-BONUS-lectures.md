# Content

1. New CSS **properties** and **techniques**:
   * More complex gradients.
   * Shapes. 
   * Clips.
   * Masks.
   * Background blending.
   * Image filters.
   * CSS variables.
   * Truly responsive images.
   * More...

2. Flexbox:
   * New way of laying out elements in a 1-dimensional row **without** using **floats**.
   * Perfect for small components.

        ![Flexbox diagram](/flexbox/flexbox-overview.png)

3. CSS grid:
   * Cutting-edge technology.
   * It allows to lay out elements in a fully-fledged 2-dimensional grid!
   * Perfect for overall page layouts and complex components.

4. The biggest **limitation** continues to be **browser support**!

## #75

* HTML:
  1. Classes are now named following the BEM signature.
     * Block
     * Element
     * Modifier.

    ~~~
    e.g:
        <figure class="pizza">
            <div class="pizza__hero">
                
            </div>

            <div class="pizza__hero--type1">

            </div>
        </figure>
    ~~~


* CSS:
  1. Use ``@import`` to import a font directly to the CSS file.

    ~~~
    e.g:
        <style>
        @import url('https://fonts.googleapis.com/css?family=Roboto');
        </style> 
    ~~~

  2. Use ``to y-axis-direction x-axis-direction`` *value* to define the **direction** of ``linear-gradient()`` *attribute* from the ``background`` *property*.
   ~~~
    e.g:
        background: linear-gradient(to bottom right, #67b26f, #4ca2cd);
    ~~~

  3. Use ``display`` *property* set to ``flex`` to define a **flexbox container**.

    ~~~
    e.g:
        .pizza{
            display: flex;
        }
    ~~~

  4. To **modify** flexbox **item**'s properties use the ``flex`` *property*. 
     * The **order** of **modifiers** is:
       1. ``growth`` defines if the item is **not allowed** to grow (0) or **is allowed** (1)
       2. ``shrink`` defines if the item is **not allowed** to shrink (0) or **is allowed** (1).
       3. ``basis`` defines the **item's width**. Can be expressed in different units.

  5. To align **all** flexbox **items** of a **container**, do it **on their container**!

    ~~~
    e.g:

        .pizza{
            max-width: 800px;
            border-radius: 4px;
            box-shadow: 0 30px 80px 10px rgba(0, 0, 0, 0.2);
            display: flex;

            align-items: center;
        }
    ~~~

  6. To align **only one** flexbox **item**, instead of all, do it **on** the item **itself** using ``align-self``.

    ~~~
    e.g:

        .pizza__price{
            flex: 0 0 50px;
            background: linear-gradient(to bottom, #67b26f, #4ca2cd);

            align-self: baseline;
        }
    ~~~

  7. **KEY**: use ``align-items`` and ``justify-content`` to **align** flexbox **items** across the cross-axis and main-axis **respectively**.

    ~~~
    e.g:

        body{
            color: #444;
            font-family: Roboto;
            padding: 50;
            background: linear-gradient(to bottom right, #67b26f, #4ca2cd);
            height: 100vh;
            
            display: flex;
            align-items: center;        /* aligns across the cross axis */ 
            justify-content: center;    /* aligns across the main axis */
        }
    ~~~
  
  8. Use ``writing-mode`` to define the **orientation** of the **text**.

  9. If an element is defined as a flexbox container and **has no** flex **items** inside, the **content** itself **becames an item**!

    ~~~
    e.g:

        .pizza__price{
        flex: 0 0 50px;
        background: linear-gradient(to bottom, #67b26f, #4ca2cd);
        color: white;
        font-size: 18px;
        writing-mode: vertical-rl;

        /* 
            ***
            because it has no items inside, the following properties only format the content!
            ***
        */
        display: flex;
        justify-content: center;
        align-items: center;
    }
    ~~~

## #76

* HTML: nothing new. Only previous content has been used here.

* CSS:
  1. ``space-between`` value used for the *property* ``justify-content``.
  
    ~~~
    e.g:
        .pizza__details{
            display: flex;
            justify-content: space-between;
        }
    ~~~
    
  2. Use ``flex-direction`` *property* to define the flexbox axis' direction.
     * Default value is ``row``.
     * Use ``column`` to invert them.
     * Remember that the **properties** of **alignment** will **remain** affecting the **same axis** despite of the rotation applied.

    ~~~
    e.g:

        .pizza__content{
            flex: 1;
            background: white;
            padding: 35px 30px;
            
            display: flex;
            flex-direction: column;
            justify-content: center;
        }
    ~~~


# Interesting websites

* W3 flexbox article <a href="https://www.w3schools.com/css/css3_flexbox.asp">here</a>.
* A complete guide to Flexbox <a href="https://css-tricks.com/snippets/css/a-guide-to-flexbox/">here</a>.