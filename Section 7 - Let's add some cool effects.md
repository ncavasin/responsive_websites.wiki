# Content

## Let's add some cool effects with jQuery
1. jQuery is the most popular JS framework.
2. jQuery makes very easy to:
   * Select and manipulate HTML elements.
   * Create animations.
   * Develop AJAX apps.

# Lectures #61-67 content

## #61

* Code download.

## #62

* CSS not used.

* jQuery:
   1. To **select*** an HTML element use ``$`` followed by the *element's* **name** between *brackets*.
   2. To **define** a **function** associated to a selected element, use ``.`` (dot) followed by the *function's* **name**.

    ~~~
    e.g:
        
        $(document).ready(function(){

        $('h1').click(function(){
            $(this).css('background-color', '#F00');
        });

    });
    ~~~

## #63

* CSS:
  1. Use ``position`` *property* combined with the ``fixed`` value to make an HTML **element** **stay** in the **same point** respective to when **scrolling**.

    ~~~
    e.g:

        .sticky{
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            background-color: rgba(255, 255, 255, 0.98);
        }
    ~~~

## #64

* CSS:
  1. Use ``z-index`` *property* to define the **vertical stacking** of HTML elements. The **greatest** the value, the **more on top** it will be *respectively* to *anothers*.

    ~~~
    e.g:
        .sticky{
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            background-color: rgba(255, 255, 255, 0.98);
            box-shadow: 0 2px 2px #efefef;
            z-index: 9999;
        }
    ~~~

* jQuery:
  1.  Used ``waypoint`` function to complete the *sticky* navigation bar based on the **scrolling direction**.

    ~~~
    e.g:
        $(document).ready(function(){

            $('.js--section-features').waypoint(function(direction){
                if(direction == "down"){
                    $('nav').addClass('sticky');
                }else{
                    $('nav').removeClass('sticky');
                }
                
            }, {
                offset: '60px'
            });   
        });
    ~~~

# Interesting jQuery plug-in websites

* Webappers <a href="http://www.webappers.com/category/components/tooltips/">here</a>.
* <a href="">here</a>.
* jQuery rain <a href="http://www.jqueryrain.com/">here</a>.
* Magnific popup <a href="https://dimsemenov.com/plugins/magnific-popup/">here</a>.
* Tooltipster <a href="https://dimsemenov.com/plugins/magnific-popup/">here</a>.
* Google Maps plugin <a href="https://www.npmjs.com/package/maplace-js">here</a>.
* Typing effect plugin <a href="https://steven.codes/typerjs/">here</a>.
* One page scroll <a href="http://www.thepetedesign.com/demos/onepage_scroll_demo.html">here</a>.
* <a href="">here</a>.