## Section 2 - Dive into HTML

* 1 - Use '\<br>' as '\n' in java.

* 2 - Use 'alt' attribute inside an "img" tag to describe the image in case the browser can't display it. 

* 3 - Use an "a" tag with a 'href' attribute to create links. Links can be externals (to another websites or content outside our project) or internals (to images or content inside our project):
  * e.g:
    *  \<a href=http://www.facebook.com>Link to facebook\<a>.
    * \<a href=logo.jpg>Link to logo image\<a>.

* 4 - Use 'target' attribute inside an "a" tag to define wheter the link should be opened. For the same tab use <em>_self</em> and for a new tab use <em>_blank</em>.
  * e.g:
    * \<a href=logo.jpg target="_self">Link to logo image\<a>.
    * \<a href=logo.jpg target="_blank">Link to logo image\<a>.

* 5 - HTML allows the definition of <strong>class</strong>es and <strong>id</strong>'s through the attributes 'class' and 'id'. This attributes can be applied to <em> any </em> tag of the HTML file but id's must be unique inside each HTML file and can be applied to one tag only.
  * e.g: 
    * \<body class='main-text> <em>...paragraph text goes here...</em>\</body>.
    * \<h1 class='header-text> <em>...header 1 text goes here...</em>\</h1>.
    * \<p id='author-text'><em>...author text goes here...</em>\</p>

* 6 - The "div" element allows to divide the web into sections, creating pseudo-containers to store our content inside them. As with other elements, "div" tag can be decorated using CSS too.
  * e.g: 
    * \<div><br>
    \<h1><em>...h1 text goes here...</em>\</h1><br>
     \<h2><em>...h2 text goes here...</em>\</h1><br>
    \<p><em>...p text goes here...</em>\</p><br>
    \</div>

* Check the <a href=https://www.w3schools.com/html/default.asp>w3 HTML course</a>.

* Check the HTML glyphs <a href=https://css-tricks.com/snippets/html/glyphs/>here</a>.