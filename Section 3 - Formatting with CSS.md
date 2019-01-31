# Content
1. Use ``"link"`` tag to **link CSSs files** to the HTML. It must be placed in the HTML ``"header"``.
    ~~~
    e.g: 
        
        <link rel="stylesheet" type="text/css" href="style.css">
    ~~~

2. CSS is **rule based**. Each rule has a **selector** (``h1, h2, p,`` etc.) and a **decoration block** (``color, font-size, font-family,``etc.).
    ~~~
    e.g: 

        h1{ 
            color : green;
            font-size: 30px;
            font-family: Arial;
        }
        
        p{
            color: crimson;
            font-size: 15px;
            font-family: Arial;
        }
    ~~~

3. Common decorations can be *combined* in a single rule to **prevent code repetition**.
    ~~~ 
    e.g: 

        h1, p{
                font-family: Arial;
        }

        h1{
            color : green;
            font-size: 30px;
        }

        p{
            color: crimson;
            font-size: 15px;
        }
    ~~~

4. We can define a basic rule that **applies to the whole body** of the HTML (its visible part) and then *override* it with specific rules.
    ~~~
    e.g: 

        body{
            color: red;
            font-family: Arial;
        }
        
        h1{ 
            color: green;
            font-size: 30px;
        }
        
        p{
            color: crimson;
            font-size: 15px;
        }
    ~~~

5. Colors in CSS are **created by the combination of red, green and blue**. Abbreviated as RGB, they're notated with two hexadecimal numbers for each color (#RRGGBB) obtaining up to 16M of colors from all the possible combinations.
    ~~~
    e.g: 

        #FF0000 => represents red color.

        #00FF00 => represents green color.

        #0000FF => represents blue.
    ~~~

6. CSS colors can have **transparency**.  In order to use it, the notation has to be different from RGB. Each color HEX value is *converted to decimal* and then and an additional fractional number is used to define the grade of transparency.<br>
    ~~~
    e.g: 

        #00FF00 => rgba(0, 128, 0, 1.0).

        #FF0000 => rgba(128, 0, 0, 0.75).
    ~~~

7. The usage of HTML classes and id's allows CSS to apply the **same decoration** to all the elements falling under the **same class/id attribute**. Use **``.``** (dot) before specifying the class name and ``#`` (hashtag) before the id.
    ~~~
    e.g: 

        .main-text{
            text-align: right;
        }
        
        .random-text{
            text-align: center;
        }
        
        .author-text{
            font-size: 22px;
        }
    ~~~

8. The usage of id's is **not a good practice** because they can't be reused! Use classes instead!

9. CSS **box model** says that every HTML element can be seen as a box. This allows the definition of the *space* between elements among other things. Everything, except the content of an element, is a CSS property and can be applied to the whole box or to a specific side (top, left, bottom or right).<br><br>
![CSS box model](https://drupal.ed.team/sites/default/files/inline-images/box-model.png)
   *  **Content**: text, images, etc.  
   *  **Padding**: transparent area around the content and inside of a box.
   *  **Border**: wraps the padding and content. Can be transparent, or not.
   *  **Margin**: space between boxes.

10.  Default CSS box model has the *disadvantage* of only setting the height and width of the content instead of the entire box (aka element). So padding, border and margin are values **added** to the height and width previously defined, which isn't a good idea.<br>**Solution:** use the "box-sizing" CSS property and set it to 'border-box' to define the height and width of the **whole box** instead of the content only.

11.  To define the properties of an element (padding, border or margin), do it inside its own rule.
     
            e.g:

                h1{
                    font-size: 40px;
                    margin-bottom: 20px;
                }
                
                h2{ 
                    font-size: 30px;
                    margin-bottom: 10px;
                }
    

12.  The ``"float"`` CSS property allows to put block elements side-by-side. It's a very interesting property because an element can be **pushed** left or right, allowing other elements to **wrap around** it.<br><br>To move other elements **to the right of the selected one**, set ``"float"`` to ``left`` => the element will be floated to the left, causing all other elements to move to its right.<br><br>To move other elements **to the left of the selected one**, set ``"float"`` to ``right`` => the element will be floated to the right, causing all other elements to move to its left.<br>
    
            e.g: 

                .blog-post{
                    background-color: #0000FF;
                    width: 75%;
                    float: left;
                }
                
                .other-posts{ 
                background-color: #00FF00;
                width: 25%;
                float: left;
                }
       

13.  The **cleanest** way of **defining the margins** of a box is using the "margin" property which is allows to set all of them in the same line. The order is clock-wise (top, right, bottom, left).
        
            e.g:

                .container{
                    margin: 20px auto 0 auto;
                }
        

14.  To **define the borders** of a box use the "border" property (border-top/right/bottom/left). Its input values are: width, type and color.

            e.g:
                
                .author-box{
                    border-top: 1px solid #808080;
                }


15.  Use the 'img' CSS selector to format all the images inside of a box that has assigned a **previously defined class**.
    
            e.g:

                .author-box{  
                    border-top: 1px solid #808080;
                    padding-top: 20px;
                }

                .author-box img{
                    height: 100px;
                    widht: 100px;
                    border-radius: 50%;
                    float: left;
                    margin-bottom: 20px;
                }


16.  Elements with **absolute positioning** can be positioned *everywhere* we want inside their parent elements **if and only if** the parent positioning *is relative*.<br>
    
            e.g: (blog-post is date's parent class)

                .blog-post{
                    width: 75%;
                    float: left;
                    padding-right: 30px;
                    position: relative; 
                }

                .date{
                    position: absolute;
                    top: 10px;
                    right: 30px;
                }
            
    
# Interesting websites

* Check the CSS reference website <a href=https://tympanus.net/codrops/css_reference/>here</a>.

* Check the CSS most used selectors <a href=https://code.tutsplus.com/tutorials/the-30-css-selectors-you-must-memorize--net-16048>here</a>.

* Take a look at some Chrome-Developer-Tools tips <a href=https://www.labnol.org/software/chrome-dev-tools-tutorial/28131/>here</a>.
