# Practice: Creating a Webpage building upon HTML basics and understanding how to use CSS

## Understanding selectors and properties to bring styling with colors, fonts, sizing, layouts, and much more...

### Practce understanding CSS Background Colors and Background Images

-   [ ] Simple practice to gain a better understanding of the power of adding CSS Styling to a webpage and how it can make it uniquely beautiful
    -   [ ] CSS or Cascading Style Sheet, is a language that paints a website with colors, fonts, layouts, and animations.
    -   [ ] CSS is used to create stunning webpages.
    -   [ ] It can enhance the user experience, and can make a webpage unquie and stand out amongst the rest.
    -   [ ] It is absolutely beautiful to see a webpage come to life and become even more beautiful.

<hr>

-   [ ] Every rule begins with a selector then followed by curly brackets {}
    -   [ ] Inside the curly brackets, declarations are made of property:value pairs seperated by a colon.
    -   [ ] Each line will end with a semicolon ; .
    -   [ ] CSS files have as many rules as desired. Even most webpages commonly used could have several hundres of CSS rules for it.

<hr>

-   [ ] CSS Selectors are used to determine which CSS elements are styled
    -   [ ] The most common type of selectors is the following:
        -   [ ] Type Selectors:
            -   [ ] Selects all the matching elements on the webpage for styling
    -   [ ] HTML elements can be selected by their HTML attributes
        -   [ ] Selecing an element by "class" is done by using a period ".", and can be used to style multiple elements with a matching "class" attribute
        -   [ ] Selecting an element by "id" is done by using a hashtag "#", and is used to style a single element with a matching "id" attribute.
    -   [ ] Instead of selecting every element with a matching class only "div" elements that either have a class of "class-name" or an "id" of "id-name".
        -   [ ] This selection is known as "targeting"

<hr>

-   [ ] CSS Background-color and Background-image properties:
    -   [ ] Background-color:
        -   [ ] Using CSS it is possible to "paint" the backgrounds of a page elements with colors
        -   [ ] The syntax for using the background-color property is as follows:
            -   [ ] <img src="img/b-background-color-syntax.png" alt="Background-color property syntax" width="315">
            -   [ ] This would be the rendered result assuming each <div> element is 250px-wide and 250px-tall:
                -   [ ] <img src="img/c-rendered-result.png" alt="Background-color rendered result" width="400">

    -   [ ] Background-image:
        -   [ ] Colors aren't the only thing that can be used as a background for elments.
        -   [ ] The background-image property is another approach and adds a background image behind an element.
        -   [ ] The syntax for using the background-image property using a url() function is as follows:
            -   [ ] <img src="img/e-background-image-syntax.png" src="Background-image Syntax" width="350">
            -   [ ] The url() function accepts a URL or file path to an image as long as it is valid
                -   [ ] <img src="img/f-rendered-result-background-image-url-function.png" alt="Rendered result using background-image property with url() function" width="400">
        -   [ ] The original size of the image might be too large for the background. The background-size property can help with this as it scale the image down to fit inside its container with "contain":
            -   [ ] <img src="img/g-backgroung-size-syntax.png" alt="Background-size Syntax" width="275">
        -   [ ] Background images may repeat if the container is larger than the image. Using the background-repeat property with the "no-repeat" option will prevent this and only have one image in the container.
            -   [ ] <img src="img/h-backgrond-repeat-syntax.png" alt="Background-repeat Syntax" width="285">

<hr>

-   [ ] The &lt;header&gt; element:
    -   [ ] Is used for the beginning of the webpage
    -   [ ] Houses the title of the webpage along with Logos
    -   [ ] The &lt;img&gt; element:
        -   [ ] Is used for all the images on the webpage

-   [ ] The &lt;nav&gt; element:
    -   [ ] This element tends to contain ordered lists, unordered lists, or even both types of lists
    -   [ ] Each &lt;li&gt; element will house an &lt;a&gt; elements with the #id-name of the desired section or part of the webpage it will be linked within the "href" attribute
        -   [ ] For instance:
            -   [ ] &lt;a href="#bg-color-section"&gt;🌸 BG Color 🌸&lt;/a&gt;
            -   [ ] <a href="#bg-color-section">🌸 BG Color 🌸</a>
            -   [ ] When the user would clixk the 🌸 BG Color 🌸 link they would then be navigated to that section of the webpage

-   [ ] The &lt;br&gt; element:
    -   [ ] Creates a new line in your code and forces whatever comes after to start on a new lin

-   [ ] The &lt;hr&gt; element:
    -   [ ] Adds a horizontal line or dividing line across the webpage
    -   [ ] Used to separate sections or different topics on a webpage

-   [ ] The &lt;main&gt; element:
    -   [ ] Is where the main information of the webpage will go
    -   [ ] The &lt;section&gt; element:
        -   [ ] This groups together pieces of similar information

-   [ ]  The &lt;footer&gt; element:
    -   [ ]  This element tends to finish off the webpage as it is located at the very bottom of the webpage and is the last set of items that will be seen
    -   [ ] For instance:
        -   [ ] A footnote on the webpage
        -   [ ] Links to different sections of the webpage
        -   [ ] A copyright symbol for copyright information
            -   [ ] & copy; -> is the symbol for copyright
        -   [ ] A link to external sources using the "href" attribute of the &lt;a&gt; element for the links in the list item to external sources
            -   [ ] &lt;a href="/privacy"&gt;Privacy&lt;/a&gt;
                -   [ ] Use the target attribute to open the link path in a new tab instead of the current page
                -   [ ] <a href="/privacy" target="_blank">Privacy</a>
                -   [ ] When the user clicks one of these external links, they would be redirected to a new page with the informat ion

<hr>

-   [ ] Encompass:
    -   [ ] HTML
    -   [ ] CSS
-   [ ] HTML:
    -   [ ] Will be the structure and skeleton of how the app will appear on the webpageWill be the structure and skeleton of how the app will appear on the webpage
-   [ ] CSS:
    -   [ ] Encompass the style of the app and give it some flair
