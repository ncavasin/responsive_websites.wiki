# Content

## The 7 steps to a fully functional website:

1. Define your project:
   * Define the goal of your project.
   * Define your audience.
   * Design with your goal and audience in mind.

2. Plan out everything:
   * Plan your content: text, images, videos, icons, etc.
   * Start thinking about visual hierarchy.
   * Define the navigation.
   * Define the site structure if it's a big project.

3. Sketch the ideas before designing them:
   * Get insipired and think about the design.
   * Sketch the ideas. Use pencils and paper to retain them.
   * Make as many sketches as needed, but don't spend time perfecting them.    
   * Never start designing without having an idea of what to build.

4. Design and develop the website:
   * Design using the guidelines and tips learnt in the **web-design** section. 
   * Do that using HTML and CSS: **design in the browser**.
   * Use the sketches, contents and planning decisions made in steps 1, 2 and 3.
   * This is the **biggest part** of building a website.

5. Optimization:
   * Optimize performance: **site speed**.
   * Search engine optimization (SEO). Make it easy to find! 

6. Launch it:
   * All you need is a webserver that will host the website to deliver it to the world.

7. Site maintenance:
   * Monitor the users behaviour and **change** the website if *needed*.
   * Update the content regularly: blog.

# Ingredients for responsive webdesign

1. Fluid grid: all layout elements are sized in **relative units** (percentajes) *instead* of absolute units (pixels).

2. Flexible images: also sized in **relative units**.

3. Media queries: allows us to specify **different** CSS style **rules** for **different** browser **widths**.

# Lectures #39-41 content

1. HTML elements: ``header``, ``nav``, ``ul``, ``li``.

2. Text over image: make image **darker**.

3. How to make images as high as the **browser viewport**.

4. How to make a vertically and horizontally **centered box**.

5. How to **design buttons**.

6. The 4 link states in CSS: ``link``, ``visited``, ``hover``, ``active``.

7. CSS3 transitions for **small animations**.

8. How to create **simple navigation**.

***

## #39

* HTML:
  1. ``<header>`` works like ``<div>`` but tells the search engines where is the header of the HTML file. It **adds semantic meaning**.
  2. When defining a link with ``href`` use ``#`` (hashtag) as value to create a dummy link replacing a **future working link**.

  3. The ``<div>`` element has been assigned to the ``hero-text-box`` beacuse it will be **centered** using CSS.
    ~~~
    e.g:

        <body>
                <header>
                    <div class="hero-text-box">
                        <h1>Goodbye junk food. Hello super healthy meals.</h1>
                        <a href="#">I’m hungry</a>
                        <a href="#">Show me more</a>
                    </div>
                </header>
        </body>
    ~~~


* CSS:
  1. Use ``background-image`` *property* to define a background image.
     * Use ``linear-gradient()`` *attribute* to define a gradient (with *transparency*) giving the background image a darker tone.

     * Use ``url()`` *attribute* to define the **path** to the background image.

  2. Use ``background-size`` *property* to define **how** the background-image **covers** the background **positioning area**.
     * Use ``cover`` *attribute* to make the background image **completely cover** the  background positioning area.

  3. Use ``background-position`` *property* to define **where** the background-image is positioned.
     * Use ``center`` *attribute* to **center** the image to the background positioning area.
    
  4. Use ``height`` *property* to define the image height.
     * Use ``100vh`` *attribute* to define the image as high as the **browser viewport**.

    ~~~        
    e.g:

        header{
            background-image: linear-gradient(rgba(0, 0, 0, 0.7), rgba(0, 0, 0, 0.7)), url(img/hero.jpg);
            background-size: cover;
            background-position: center;
            height: 100vh; 
        }
    ~~~     

  5. To **center a box**, define a HTML ``<div>`` and assign it a class name. Then define a CSS rule for that class with the following features:
     * **Absolute positioning**.
     * **Same** width as the rows' width (normally 1140px).
     * **Top** and **left** margins at **50%** far from the containig box (``<div>``) margins.
     * Use the ``transform`` *property* with the ``translate()`` *attribute* to **place** the **box** in the desired position.
       * ``translate(-50%, -50%)`` **moves** the box **half** of its height **up** and **half** of its width to the **left**.
   
    ~~~
    e.g:

        .hero-text-box{
            position: absolute;
            width: 1140px;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
        }
    ~~~

***
## #40 

* HTML:
  1. Assign a **"super class"** (``btn``) to the dummy buttons to **share** the common CSS styling. Then assign them a **"sub class"** (``btn-full`` and ``btn-ghost``) to have their exclusive CSS styling.

    ~~~
    e.g:
    
                <div class="hero-text-box">
                    <h1>Goodbye junk food.<br>Hello super healthy meals.</h1>
                    <a class="btn btn-full" href="#">I’m hungry</a>
                    <a class="btn btn-ghost" href="#">Show me more</a>
                </div>
    ~~~

* CSS:

  1. Use ``text-transform`` *property* to modify the **text capitalization**.
     * Possible *attributes* are: ``uppercase``,  ``lowercase`` and ``capitalize``.

  2. Use ``letter-spacing`` to define  the **space** between every **letter**.
     * Use **px** as unit value. 1px should be fine.

  3. Use ``word-spacing`` to define the **space** between the every **word**.
     * Use **px** as unit value. 4px should be fine.

    ~~~
    e.g:

        h1{
            margin-top: 0;
            margin-bottom: 20px;
            color: #ffffff;
            font-size: 240%;
            font-weight: 300;
            text-transform: uppercase;
            letter-spacing: 1px;
            word-spacing: 4px;
        }
    ~~~

  4. In the **CSS box-model** there is a *third* element, called **inline-block** is like an inline-element but it can have **padding and margin** but it **doesn't forces** linebreaks.

  5. Use ``display`` *property* combined with the ``inline-block`` *attribute* to define an element as an **inline-block**.
     * Then define the ``margin`` and/or ``padding`` *attributes* as if it were an inline-element.

  6. Use ``text-decoration`` *property* to define the decoration applied to text.
     * Use ``none`` *attribute* to **remove** the text-underline from the buttons.

  7. Use ``border-radious`` *property* to make the buttons round-shaped.
     * Define an exaggerated value like ``200px``. 

    ~~~
    e.g:

        .btn{
            display: inline-block;
            padding: 10px 30px;
            text-decoration: none;
            border-radious: 200px;
        }
    ~~~ 

  8. Links in general (ergo *buttons*) can have **4 different states**:
     * Link (normal state).
     * Visited (after clicked).
     * Hover (mouse over it).
     * Active (being clicked).
  
  9. To define how every link state should look CSS has **pseudo-classes**. They are defined with a **``:``** (colon) **after** the class name.

     ~~~
     e.g:

        .btn:link,
        .btn:visited{
            display: inline-block;
            padding: 10px 30px;
            text-decoration: none;
            border-radious: 200px;
        }

        .btn:hover,
        .btn:active{
            background-color: #cf6d17;    
        }
     ~~~  
  
  10. Use CSS**3** ``transition`` *property* to create **smooth transitions** from one *link state* to another.
      * The *attribute/s* are the **name** of the **property** that we want to be affected and the **time**  that the transition should **last**. 
  
    ~~~
    e.g:
        .btn:link,
        .btn:visited{
            display: inline-block;
            padding: 10px 30px;
            text-decoration: none;
            border-radious: 200px;
            transition: background-color 0.5s, border 0.5s, color 0.5s;
        }
    ~~~

## #41

* HTML:
  
  1. Use ``<nav>`` to define a **navigation bar**. Usually placed in the Header section.
  
  2. Use ``<ul>`` to define an **unordered list**.
  
  3. Use ``<li> `` to define an **element** *inside* an unordered list.

    ~~~
    e.g:

        <nav>
            <div class="row">
                <img src="/omnifood/resources/img/logo-white.png" alt="Omnifood logo" class="logo">
                
                <ul class="main-nav">
                    <li> <a href="#">Food delivery</a> </li>
                    <li> <a href="#">How it works</a> </li>
                    <li> <a href="#">Our cities</a> </li>
                    <li> <a href="#">Sign up</a> </li>
                </ul>
            </div>
        </nav>
    ~~~
      
* CSS:
  
  1. Use ``list-style`` *property* to tweak unordered lists (``<ul>``).
     * Set it to ``none`` to remove the bullet points. 

    ~~~
    e.g:

        .main-nav{
            float: right;
            list-style: none;
            margin-top: 55px;
        }
    ~~~

  2. Remember: to **select an element** *inside* a box use a **space** between the box's class and the element to decorate.   
    ~~~
    e.g: (selecting and decorating al <li> elements inside the "main-nav" class)
            
        .main-nav li{
            display: inline-block;
            margin-left: 40px;
        }
    ~~~ 

  3. **Divide** the original font-size by the pixel size we want. The result is the **percentage value** we need to define in ``font-size``.


# Lectures #42-43 content

1. How to put content on a website directly from CSS with the ``:after`` **pseudo-class**.

2. Use the fluid-grid for the first time.

3. Learn how to use icons.

***

## #42

* HTML:
  1. Use ``<section>`` tag to define **sections** in the website.

  2. Each webpage *should* only have **one** ``<h1>`` element.

  3. Use ``&mdash;`` HTML entity to define a *larger* dash.

    ~~~
    e.g:

        <section class="section-features">
                <div class="row">
                    <h2>Get food fast &mdash; not fast food.</h2>

                    <p class="long-copy">
                            Hello, we’re Omnifood, your new premium food delivery service.
                            We know you’re always busy. No time for cooking.
                            So let us take care of that, we’re really good at it, we promise!
                    </p>
                </div>
                
                <div class="row">
                    <div class="col span-1-of-4">
                        <i class="icon ion-ios-infinite"></i>
                        <h3>Up to 365 days/year</h3>
                        <p>
                            Never cook again! We really mean that. 
                            Our subscription plans include up to 365 days/year coverage. 
                            You can also choose to order more flexibly if that's your style.
                        </p>
                    </div>
                </div>
            </section>
    ~~~

## #43

* HTML:
   1. To **extend** a *previously defined* class, **add** a sub-class using a ``" "`` (white space) followed by the sub-class' name.
      * This will allow **extending and redefining** the CSS *decoration*.
    ~~~
    e.g: extending "icon ion-ios-infinite" class hierarchy with the "icon-big" sub-class

        <div class="col span-1-of-4 box">
            <i class="icon ion-ios-infinite icon-big"></i>
            <h3>Up to 365 days/year</h3>
            <p>
                Never cook again! We really mean that. 
                Our subscription plans include up to 365 days/year coverage. 
                You can also choose to order more flexibly if that's your style.
            </p>
        </div>
    ~~~

* CSS:
  1. Use ``:after`` *pseudo-class* to **add content** to the website just with CSS.
     * Combine it with the ``display`` *property* and set it to ``block``.
     * **All** *pseudo-classes* must have a ``content`` *property* **specified**. 
       1. Set it to ``" "`` (empty space) when no words should appear.
    ~~~
    e.g: 
        h2:after{
        display: block;
        height: 2px;
        background-color: #e67e22;
        content: " ";
    }
    ~~~ 
  2. Whenever we have **font-icons**, treat them **as fonts** *applying* font *properties*.

  3. **Remember** that ``display: block`` **forces** line breaks!

  4. Extending the ``"icon ion-ios-infinite"`` class hierarchy with the ``"icon-big"`` sub-class to redefine icon's properties.
    
    ~~~
    e.g:
        .icon-big{
            font-size: 350%;
            display: block;
            color: #e67e22;
            margin-bottom: 10px;
        }
    ~~~   
   
# Lectures #44-45 content

1. How to **make a grid** of beautiful images.

2. How to make a nice **zoom-in transition**, only using CSS.

3. A way to make <img> elements **darker**.

***

## #44

* HTML:
  1. To make a *full-screen-width* grid use **unordered lists**.
     * Each ``<ul>`` defines a column and each ``<li>`` defines a row.
     * Use ``<figure>`` to be able to **insert an image** inside each ``<li>``.
     * Use ``<img>`` to define the image ``src`` and ``alt`` attributes.
  
    ~~~
    e.g: only showing one column

        <ul class="meals-showcase">
            <li>
                <figure class="meal-photo">
                    <img src="/omnifood/resources/img/1.jpg" alt="Korean bibimbap with egg and vegetables">
                </figure>
            </li>
            <li>
                <figure class="meal-photo">
                    <img src="/omnifood/resources/img/2.jpg" alt="Simple italian pizza with cherry tomatoes">
                </figure>
            </li>
        </ul>
    ~~~

## #45

* CSS:
  1. Use ``transform`` *property* combined with the ``scale()`` attribute in order to *zoom in* images.
     * When using ``scale()`` with values > 1, the images will **overflow** its container.
  
  2. **In the image's container** use ``overflow`` *property* and set it to ``hidden`` to **only show** the part of the image that is inside of the container.

  3. Use ``opacity`` *property* and set it to ``0.7`` to give the image a grade of **transparency**.
     * If we want the image to be **darker**, set the ``background-color`` of the containter to ``#000`` (black).

    ~~~
    e.g:

        .meal-photo{
            width: 100%;
            margin: 0;
            overflow: hidden;
            background-color: #000000;
        }

        .meal-photo img{
            opacity: 0.7;
            width: 100%;
            height: auto;
            transform: scale(1.15);
            transition: transform 0.5s, opacity 0.5s;
        }

        .meal-photo img:hover{
            opacity: 1;
            transform: scale(1.05);        
        }
    ~~~

# Lectures #46-47 content

1. How to **draw circles** with CSS.

2. Cool technique to **make separations** between sections.

3. How to incorporate App Store and Play Store buttons.

***

## #46

* Nothing new. Only previous content has been used here.

## #47

* CSS:
  1. Use CSS **selectors** ``:first-child`` and ``:last-child`` to **extend** a class **behaviour**. They *select* the **first** and **last** *childs* of the class affected.

    ~~~
    e.g:
        .steps-box{
            margin-top: 30px;
        }

        .steps-box:first-child{
            text-align: right;
            padding-right: 3%;
        }

        .steps-box:last-child{
            padding-left: 3%;
            margin-top: 70px;
        }
    ~~~

  2. Use CSS **selector** ``:last-of-type`` in the same way of the previous two. It *selects* the the **last sibiling** of the class affected.

    ~~~
    e.g:
        .works-step{
            margin-bottom: 50px;
        }

        .works-step:last-of-type{
            margin-bottom: 80px;
        }
    ~~~
  3. The following class ``clear-fix`` is used to remove the ``float`` effects added. It is not necessary to understand it now.

    ~~~
    e.g:

        .clear-fix{
            zoom: 1;
        }

        .clear-fix::after{
            content: '.';
            clear: both;
            display: block;
            height: 0;
            visibility: hidden;
        }
    ~~~

  4. *Tip*: use a very subtle grey color (``#f4f4f4``) to **divide sections** in an elegant way.

    ~~~
    e.g:

        .section-steps{
            background-color: #f4f4f4;
        }
    ~~~

# Lectures #48-49 content

1. Practice the skillset learnt.

2. How to use small icons aligned with some text.

3. How to style generic links.

***

## #48

* Nothing new. Only previous content has been used here.

## #49

* CSS:
  1. *Tip*: to aling text and icons use **negative** values for ``margin`` *property*.
    ~~~
    e.g:

        .icon-small{
            display: inline-block;
            width: 30px;
            text-align: center;
            color: #e67e22;
            font-size: 120%;
            margin-right: 10px;

            /* secret to align text and icons */
            line-height: 120%;
            vertical-align: middle;
            margin-top: -5px;
        }
    ~~~
   
  2. Use ``border-bottom`` and ``padding-bottom`` *properties* to **style** generic **links** and give them a **custom underlining** instead of the default one.
    ~~~
        e.g:

            a:link,
            a:visited{
                color: #e67e22;
                text-decoration: none;
                padding-bottom: 1px;
                border-bottom: 1px solid #e67e22;
                transition: border-bottom 0.2s, color 0.2s;
            }

            a:hover,
            a:active{
                color: #555555;
                border-bottom: 1px solid transparent;
            }
    ~~~

  3. *Tip*: set ``border`` to ``0`` when we **don't** want the the generic-link-styling.

    ~~~
    e.g:
        .button-app:link,
        .button-app:visited{
            border: 0;
        }
    ~~~

# Lectures #50-51 content

1. How to create a beautiful brackground-image effect.

2. How to effectively communicate what customers have to say.

***  

## #50

* HTML:
  1. Use ``<blockquote> `` tag to **quote** something from *another* source.
  2. Use ``<cite>`` tag to represent a **reference** to a creative work.

    ~~~
    e.g:

        <div class="col span-1-of-3">
            <blockquote>
                Omnifood is just awesome! I just launched a startup which leaves me with no time for cooking, so Omnifood is a life-saver. 
                Now that I got used to it, I couldn't live without my daily meals!
                <cite><img src="/omnifood/resources/img/customer-1.jpg">Alberto Duncan</cite>                            
            </blockquote>
        </div>
    ~~~

## #51

* CSS:
  1. Use ``background-attachment`` *property* and set it to ``fixed`` to make the background-image **stay fixed** when *scrolling*. It'a very elegant effect.

    ~~~
    e.g:

        .section-testimonials{
            background-image: linear-gradient(rgba(0, 0, 0, 0.8), rgba(0, 0, 0, 0.8)), url(/omnifood/resources/css/img/back-customers.jpg);
            background-size: cover;
            color: #FFF;
            background-attachment: fixed;
        }
    ~~~

  2. **Always** show testimonies or quotes in *italic* using ``font-style`` *property* set to ``italic``.

    ~~~
    e.g:

        blockquote{
            padding: 2%;
            font-style: italic;
        }
    ~~~

  3. Use ``:before`` **pseudo-class** to **insert** content **before** the content of the *affected* class.

  4. Use the ``content`` *property* to define the content to be **inserted** with the ``:before`` **pseudo-class**.
     * Use the **CSS Glyphs** to **insert** *special characters*.

    ~~~
    e.g:

        blockquote{
            padding: 2%;
            font-style: italic;
            line-height: 145%;
            position: relative;
            margin-top: 40px;
        }

        blockquote:before{
            content: "\201C";
            font-size: 500%;
            display: block;
            position: absolute;
            top: 0;
            left: -5px;
        }
    ~~~


# Lectures #52-53 content

1. Design with border radius.

2. How to create box shadows with CSS.

***  

## #52

* Nothing new. Only previous content has been used here.


## #53

* HTML:
  1. Use ``<span>`` element to **style** some *text* **different** than the rest.
     * When used, it is a **child** of the element it *stands within* and **inherits** its *properties*!

    ~~~
    e.g:

        <div>
            <h3>Starter</h3>
            <p class="plan-price">$19 <span>/ meal</span></p>
            <p class="plan-price-meal">That’s only 13.30$ per meal</p>
        </div>
    ~~~

* CSS:
  1. Use ``box-shadow`` *property* to make a box **stand-out** from the rest of the background.
     * First value is for X-axis offset.
     * Second value is for Y-axis offset.
     * Third value is for the blur (expressed in px generally).
     * Fourth value is for the color.

    ~~~
    e.g:

        .plan-box{
            background-color: #FFF;
            border-radius: 5px;
            width: 90%;
            margin-left: 5%;
            box-shadow: 0 2px 2px #efefef;
        }
    ~~~

# Lectures #54-55 content

1. How to use a set of new HTML elements to create forms: ``form``, ``label``, ``input``, ``select``, ``option`` and ``textarea``.

2. How to style these elements.

***  

## #54

* HTML:
  1. A ``<form>`` is a *group* of **input elements** where all of those elements are grouped.
     * The ``method`` *attribute* is the **HTTP method** used to *send* the form.
     * The ``action`` *attribute* is the **script** that *handles* how the form will be *sent*.

  2. Use ``<label>`` element to **represent** a *caption* of the UI.
     * Use the ``for`` *attribute* to **link the label** with the **input** method's attribute ``name``. It's very handy!

  3. Use ``<input>`` element to insert a **data** type **field** to let the user *edit* it.
     * Use the ``type`` *attribute* to define the type of input. Normally is set to ``text``. 
     * Use the ``name`` *attribute* to assign the input field a **name**.
     * Use the ``id`` *attribute* to assign the input field an **id**.
     * Use the ``placeholder`` *attribute* as an example of the **expected** input.
     * Use the ``required`` *keyword* to tell the browser that the field is **obligatory**.

  4. Use the ``<select>`` element to create a **drop-down box**.

  5. Use the ``<option>`` element to define an **option** of the box.
     * Use the ``value`` *attribute* is used to **search** for the **script** that will **handle** the form once it is *sent*.
     * Use the ``selected`` **keyword** to make that option the **default** one.

  6. Use the ``<textarea>`` element to define a **multiline** text edit for the user.
     * Use the ``name`` *attribute* to assign the element field a **name**.
     * Use the ``placeholder`` *attribute* as an example of the **expected** input.

    ~~~
    e.g:

        <div class="row">
            <form method="POST" action="#" class="contact-form">
                
                <div class="row">
                    <div class="col span-1-of-3">
                        <label for="name">Name</label>
                    </div>
                    <div class="col span-2-of-3">
                        <input type="text" name="name" id="name" placeholder="Your name" required>
                    </div>
                </div>

                <div class="row">
                    <div class="col span-1-of-3">
                        <label for="find-us">How did you find us?</label>    
                    </div>
                    <div class="col span-2-of-3">
                        <select name="find-us" id="find-us">
                            <option value="friends" selected>Friends</option>
                            <option value="search">Search engine</option>
                            <option value="ad">Advertisement</option>
                            <option value="other">Other</option>
                        </select>
                    </div>
                </div>
                <div class="row">
                    <div class="col span-1-of-3">
                        <label for="news">Newsletter?</label>
                    </div>
                    <div class="col span-2-of-3">
                        <input type="checkbox" name="news" id="news" checked> Yes, please
                    </div>
                </div>

                <div class="row">
                    <div class="col span-1-of-3">
                        <label>Drop us a line</label>
                    </div>
                    <div class="col span-2-of-3">
                        <textarea name="message" placeholder="Your message "></textarea>
                    </div>
                </div>

                <div class="row">
                    <div class="col span-1-of-3">
                        <label>&nbsp;</label>
                    </div>
                    <div class="col span-2-of-3">
                        <input type="submit" value="Send it!">
                    </div>
                </div>
            </form>
        </div>
    ~~~




## #55

* CSS:
  1. Use the ``[type]`` *class* **selector** to select **all input** elements of the **defined** type.

    ~~~
    e.g: selecting all text and email input elements

        input[type=text],
        input[type=email],
        select, 
        textarea{
            width: 100%;
            padding: 7px;
            border-radius: 3px;
            border: 1px solid #ccc;
        }
    ~~~

  2. It **also** works with **pseudo-classes**!

    ~~~
    e.g: selecting all submit input buttons that are hovered or active

        .btn:hover,
        .btn:active,
        input[type=submit]:hover,
        input[type=submit]:active{
            background-color: #cf6d17;    
        }
    ~~~

# Lectures #56-57 content

1. How to build a simple but effective footer.

2. A cool way of using social icons.

***  

## #56

* Nothing new. Only previous content has been used here.

## #57

* Nothing new. Only previous content has been used here.


# Interesting websites

* Check the "Periodic table of Web Design Process" <a href=https://www.newdesigngroup.ca/website-design/web-design-process-infographic>here</a>.

* Responsive grid system <a href=http://www.responsivegridsystem.com>here</a>.

* Get random user profiles <a href=http://randomus>here</a>.

* Subtle hover effects <a href=https://tympanus.net/codrops/2014/06/19/ideas-for-subtle-hover-effects>here</a>.

* Social network colors <a href=https://www.designpieces.com/2012/12/social-media-colours-hex-and-rgb>here</a>.

* Up-to-date browser support tables for CSS and HTML <a href=https://caniuse.com>here</a>.
  
* Nice icons <a href="https://github.com/ionic-team/ionicons.git">here<a>.
