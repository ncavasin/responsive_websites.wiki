# Content

## Responsive design
1. Media queries are what will **enable** our website to call **different** CSS style **declarations** based on the **current** browser **width** or the mobile device that **displays** the website. 

2. This media queries will **trigger** at different **breakpoints**. The breakpoints are **screen widths** at which we want our **website** to **change** the way it **looks** in order to *look good* in *all* devices. 
   
3. The **standard** breakpoints are for tablets and for mobile. This diagram shows some *possible* breakpoints. We will **define** media queries **based** on those **breakpoints**.
    ![Standard mobile breakpoints](https://aukera.es/blog/imagenes/imagen4.png)

# Lectures #58-60 content

1. How to define **media queries** using the standard **breakpoints** for mobile devices and tablets.

2. **Adapting** CSS rules to **different** browsers.

***

## #58

* HTML:
  1. ``<meta name="viewport" content="width=device-width, initial-scale=1.0">`` **tells** *mobile* devices that they **should not** *zoom out* the page but instead **start** with a **scale of 1**.

    ~~~
    e.g:

        <head>

            <meta name="viewport" content="width=device-width, initial-scale=1.0">

            <link rel="stylesheet" type="text/css" href="vendors/css/normalize.css">
        
            <link rel="stylesheet" type="text/css" href="vendors/css/grid.css">

            <link rel="stylesheet" type="text/css" href="resources/css/style.css">

            <link rel="stylesheet" type="text/css" href="resources/css/queries.css"

            <link href="https://fonts.googleapis.com/css?family=Lato:100,300,300i,400" rel="stylesheet">

            <link rel="stylesheet" type="text/css" href="vendors/css/ionicons.min.css">
            <title>Omnifood</title>

        </head>
    ~~~

* CSS:
  1.  Use the ``@media`` queries to modify **all** necesary styling in order to make the website **responsive**.
  
  2. Queries syntax is ``@media only screen and (max-width: `` **width_in_pixels**``)``
     * **width_in_pixels** is equivalent to the different breakpoint values. 
     * Inside of each query **redefine** older **rules** with *new* properties/values in order to **adapt** the **styling** to the different *breakpoints*.

    ~~~
    e.g:

        /* Small tablet to big tablet: from 768px to 1023px */
        @media only screen and (max-width: 1023px){
                
            body{ font-size: 18px;}
            
            section{ padding: 60px 0;}

            .long-copy{
                width: 80%;
                margin-left: 10%;
            }

            .steps-box{ margin-top: 10px; }

            .steps-box:last-child{ margin-top: 10px;}

            .works-step{ margin-bottom: 40px; }

            .works-step p{ margin-right: -4px;}

            .works-step:last-of-type{ 
                margin-top: 20px;
                margin-bottom: 60px; 
            }

            .app-screen{ width: 60%; }

            .button-app img{ margin-right: 0;}
            
            .icon-small{
                width: 17px;
                margin-right: 5px;
                padding-top: 5px;
            }

            .city-feature{ font-size: 85%; }

            .plan-box div{ font-size: 90%; }

            .plan-box ul li{ font-size: 80%; }

            .contact-form{ width: 85%; }  
        }
    ~~~

## #59

* Nothing new. Only previous content has been used here.

## #60

* HTML:
  1. Use ``<script>`` element to **embed** JS **scripts**.
     * Use ``src`` *attribute* to specify where the **script** is **located**.

* CSS:
  1. In an **ideal** world all the website should **display** the **same** in **every** broswer. However, that **isn't** what really happens.

  2. Each browser has its own **CSS prefixes** which only apply to them specifically:
   
        ![CSS vendor specific](https://www.browserwork.com/slides/images/vendor_specific_prefix.png)

  3. Consider installing an **extension** that **autoformats** the needed CSS properties **automagically** to avoid doing it manually.

# Interesting websites

* Preview your website on multiple mobile devices at once <a href="https://www.responsinator.com/">here</a>.

* JavaScript script for making old browsers correctly interpret media queries <a href="https://www.jsdelivr.com/package/npm/respond.js">here</a>.

*  Another JS script for making old browsers correctly interpret HTML5 elements <a href="https://www.jsdelivr.com/package/npm/html5shiv">here</a>.

* JS script that allows using CSS3 pseudo-classes in IE 6-7-8 <a href="https://www.jsdelivr.com/package/npm/selectivizr">here</a>.

* **Remember** to visit <a href="http://caniuse.com">can i use</a> website to check **in which browser** CSS3 properties are **supported**.