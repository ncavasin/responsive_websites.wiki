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

## #65

* jQuery:
  1. Used jQuery to create a smooth **scrolling effect**. Its main *disadvantage* is that it **isn't generic**.
     * Had to **modify** the HTML *adding* a new JS-exclusive-use **class** to the *button* element.
     * Then **added** another new JS-exclusive-use class to the *section* element that the button *points to*.
     * Used the jQuery script to **link** them and create the smooth scrolling effect.

    ~~~
    e.g:

        $('.js--scroll-to-plans').click(function(){
            $('html, body').animate({scrollTop: $('.js--section-plans').offset().top}, 1000);
        });
    ~~~

  2. Used a **generic** plug-in to **replace** that smooth scrolling effect. 
     * Had to **modify** the **HTML anchors** *adding* a unique **prefix**.
     * Then **added** an ``id`` *attribute* that **matches** that **anchors prefix**.
     * Snippet:
    ~~~
    // Select all links with hashes
    $('a[href*="#"]')
    // Remove links that don't actually link to anything
    .not('[href="#"]')
    .not('[href="#0"]')
    .click(function(event) {
    // On-page links
    if (
        location.pathname.replace(/^\//, '') == this.pathname.replace(/^\//, '') 
        && 
        location.hostname == this.hostname
    ) {
        // Figure out element to scroll to
        var target = $(this.hash);
        target = target.length ? target : $('[name=' + this.hash.slice(1) + ']');
        // Does a scroll target exist?
        if (target.length) {
        // Only prevent default if animation is actually gonna happen
        event.preventDefault();
        $('html, body').animate({
            scrollTop: target.offset().top
        }, 1000, function() {
            // Callback after animation
            // Must change focus!
            var $target = $(target);
            $target.focus();
            if ($target.is(":focus")) { // Checking if the target was focused
            return false;
            } else {
            $target.attr('tabindex','-1'); // Adding tabindex for elements not focusable
            $target.focus(); // Set focus again
            };
        });
        }
    }
    });
    ~~~


* HTML: 
  1. Modifications made to use our jQuery script.

    ~~~
    e.g:
        <div class="hero-text-box">
            <h1>Goodbye junk food.<br>Hello super healthy meals.</h1>
            <a class="btn btn-full js--scroll-to-plans" href="#">I’m hungry</a>
            <a class="btn btn-ghost js--scroll-to-start" href="#">Show me more</a>
        </div>

        <section class="section-plans js--section-plans">
            section_content_here
        </section>

        <section class="section-features js--section-start">
            section_content_here
        </section>
    ~~~

  2. Modifications made to use the vendor jQuery plug-in.

    ~~~
    e.g:

        <ul class="main-nav">
            <li><a href="#features">Food delivery</a></li>
            <li><a href="#meals">How it works</a></li>
            <li><a href="#cities">Our cities</a></li>
            <li><a href="#plans">Sign up</a></li>
        </ul>

        <section class="section-features js--section-features" id="features">
            section_content_here
        </section>

        <section class="section-meals" id="meals">
            section_content_here
        </section>

        <section class="section-cities" id="cities">
            section_content_here
        </section>
        
        <section class="section-plans id="plans">
            section_content_here
        </section>
    ~~~

## #66

* HTML:
  1. Modified HTML again to use the ``waypoint`` jQuery plug-in and some **animations** in CSS. Check the whole ``index.html`` file to view them.

* CSS:
  1. Added a vendor ``animated.css`` file that has all the animations used by the jQuery script. **Check** them **<a href="https://daneden.github.io/animate.css/">here</a>.**

* jQuery:
  1. Modified the ``script.js`` file to add some **animations** on-scroll *combining* ``waypoint`` plug-in with the ``animated.css`` file.

    ~~~
    e.g:

        /* CSS animations on scroll */
        $('.js--wp-1').waypoint(function(direction){
            $('.js--wp-1').addClass('animated fadeIn');
        }, {
            offset: '50%'
        });  

        $('.js--wp-2').waypoint(function(direction){
            $('.js--wp-2').addClass('animated fadeInUp');
        }, {
            offset: '50%'
        });  

        $('.js--wp-3').waypoint(function(direction){
            $('.js--wp-3').addClass('animated pulse');
        }, {
            offset: '50%'
        });  
    ~~~

## #67

* HTML:
  1. Added a new button and image

* CSS:
  1. Use ``cursor`` *property* to define the **image** of the **cursor** and set it to ``pointer`` to change it when the mouse is **positioned** over a **link**.

    ~~~
    e.g:

        .mobile-nav-icon{
            float: right;
            margin-top: 30px;
            cursor: pointer;
            display: none;
        }
    ~~~

  2. **Modified** ``queries.css`` to make the navigation bar **responsive**.
     

* jQuery:
  1. Added a **deployable** navigation **menu** with the following code.

    ~~~
    e.g:
        /* Mobile navigation */
        $('.js--nav-icon').click(function(){
            var nav = $('.js--main-nav');

            nav.slideToggle(200);

            var icon = $('.js--nav-icon i');

            if(icon.hasClass('icon ion-md-menu')){
                icon.addClass('icon ion-md-close');
                icon.removeClass('icon ion-md-menu');
            }else{
                icon.removeClass('icon ion-md-close');
                icon.addClass('icon ion-md-menu');
            }
        });
    ~~~

# Interesting jQuery plug-in and CSS animations websites

* CSS animations <a href="https://daneden.github.io/animate.css/">here</a>.
* Webappers <a href="http://www.webappers.com/category/components/tooltips/">here</a>.
* jQuery rain <a href="http://www.jqueryrain.com/">here</a>.
* Magnific popup <a href="https://dimsemenov.com/plugins/magnific-popup/">here</a>.
* Tooltipster <a href="https://dimsemenov.com/plugins/magnific-popup/">here</a>.
* Google Maps plugin <a href="https://www.npmjs.com/package/maplace-js">here</a>.
* Typing effect plugin <a href="https://steven.codes/typerjs/">here</a>.
* One page scroll <a href="http://www.thepetedesign.com/demos/onepage_scroll_demo.html">here</a>.
* <a href="">here</a>.