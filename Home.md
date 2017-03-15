Welcome to the docs wiki!

_The following documentation is about the structure of Izenda 7's Wiki Documentation hosted at https://www.izenda.com/docs/ ._


# Structure

## Initial Structure
_The initial structure of the Izenda 7 Wiki was created in an effort to port the content from one platform (MediaWiki) to another (Sphinx). This structure includes modifications to the Wiki before 03/15/17._
* _build  
* _static : Defines a location for images and Custom CSS
  * images : The location of all images found within Izenda 7's Wiki
  * css : The location of custom CSS 
* _templates
* common
* faq : Defines pages for  [Frequently Asked Questions](https://www.izenda.com/docs/faq/.faq.html)
* install : Defines pages for  [Installation and Maintenance Guides](https://www.izenda.com/docs/install/.install.html)
* intro : Defines pages for  introductory pages found in the [Introduction](https://www.izenda.com/docs/intro/.intro.html)
* ref : Defines pages for reference topics such as the [Glossary ](https://www.izenda.com/docs/ref/.glossary.html) and [System Reference](https://www.izenda.com/docs/ref/.system_reference.html)
* ui : Defines pages for the [User Guide](https://www.izenda.com/docs/ui/.user_guide.html) and the [Administrator Guide](https://www.izenda.com/docs/ui/.administrator_guide.html)


## Structural Guidelines
### Images
* All images are located at ./_static/images
* When adding an image to this file structure, adhere to the following convention
  * Create a folder for the category. For instance, if you are adding images to the introduction section, create a folder named "intro"
  * Within the category folder, create a folder for your topic. If you are adding images to the category landing page, create a folder named "root." For instance, if you are adding an image to the Izenda Concepts page, create a folder labeled "Izenda_Concepts
  * Add your image with a meaningful name. For instance, if you are uploading an image of your really awesome logo, name the image really_awesome_logo.png
  * Now, you can reference the image with the file structure ./_static/images/intro/Izenda_Concepts/really_awesome_logo.png
* To reference an image within a page, refer to the guidelines found [here](http://docutils.sourceforge.net/docs/user/rst/quickstart.html#images)

### Pages
* Pages are written in RST and then later compiled into HTML
* If you create a new page, adhere to a similar structure outlined for images
  * Category folders have been created (outlined in the file structure above). For instance, if you are adding pages to the introduction page, create a folder named "intro"
  * Within the category folder, create a folder for your topic. For instance, if you are adding a topic for really awesome things you can do with Izenda, create a folder labeled "Really_Awesome_Things_You_Can_Do_With_Izenda"
* To reference a page within a page, refer to the guidelines found [here](http://www.sphinx-doc.org/en/stable/markup/inline.html)

## Styling Guidelines

### Sphinx Styling
* Sphinx uses prebuilt themes to style your Wiki page
* For more information, refer to the guide found [here.](http://www.sphinx-doc.org/en/stable/theming.html)

### Modifying Izenda's CSS
* Izenda's custom CSS is located at ./_static/css/custom.css
* To modify the navigation pane:
  * div.wy-side-nav-search

### Modifying Logo Image and Favicon
* Logo images and favicons are set within your conf.py file.
  * Locate the resource that you would like to define and un-comment it within the file. For instance, if I wish to add a logo to the theme, I would find un-comment "html_logo" and modify it to say "html_logo = 'image/global/logo.png'"

# Page Formatting
## RST Overview
### Title 
* CREATES SIDE PANEL CLICKABLE LINK <br>
`   My Title `<br>
`------------` <br>

### Section Heading
* CREATES SIDE PANEL CLICKABLE LINK UNDER A TITLE <br>
`==========` <br>
`My Heading` <br>
`==========` <br>

### Sub Section Heading
* CREATES A SIDE PANEL CLICKABLE LINK UNDER A HEADING <br>
`--------------` <br>
`My Subheading`  <br>
`--------------` <br>

### Images <br>

`.. figure::  /sub_folder_of_project_directory/sub_sub_folder/fileName.png` <br>
`	:scale: 100 %` <br>
`	:alt: Alternative text that would be displayed in place of the image` <br>

### Numbered List <br>
`#. Entry one` <br>
`#. Entry two` <br>
`#. Entry three` <br>
Alternatively, <br>
`1. one` <br>
`2. two` <br>
`3. three` <br>

### Bullets <br>
`*. Bullet 1` <br>
`*. Bullet 2` <br>
`*. Bullet 3` <br>
### Nesting Elements
* RST is spatially sensitive. Nesting can be accomplished with indentation.

### Tables
* If you have an excel spreadsheet saved as a csv, you can devise and quick “Find and Replace” of commas in your favorite text editor.
* All spacing has to line up visually in your text editor to make a chart.
* Try the [Pandoc Converter](http://pandoc.org/ ) for large tables

`+----+----+----+` <br>
`| A  | B  | C  |` <br>
`+----+----+----+` <br>
`| 1  | 2  | 3  |` <br>
`+----+----+----+ `<br>
`| x  | y  | z  |` <br>
`+----+----+----+` <br>

# Modifying the contents  of Izenda 7's Documentation
## Prerequisites
* Ensure that Python and Sphinx are installed
* Clone/checkout a branch of the documentation on GitHub.
## Updating Documentation
If these steps are not taken, your changes will not take effect. 
1. On your Windows machine, open powershell/Cygwin and navigate to the directory of the wiki on your current machine. e.g. C:\source\documentation
2. Edit an RST file located within this directory with your favorite text editor. SAVE.
3. Return to your command line. Ensure that you are in the directory containing your branch (e.g., C:\source\documentation). Both examples below assume everything is in the "documentation" folder and you are one level above that.
* The following command runs Sphinx’s makefile (located in our main project directory) and we are telling it to build our solution at html. Other formats are available including pdf.

`.\make.bat html documentation .\documentation\ `

* You can also run your command manually, as follows:

`sphinx-build -b html documentation documentation/html`

4. Refresh your web page.
5. If no noticeable changes occur, run `.\make.bat clean` to clean your solution and repeat steps 3 and 4.
6. Push changes.



