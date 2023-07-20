# Preface

CSS editing for CSB can be pretty tricky. This page here will mostly cover very basic styling in the case you need to add or replace components on the sheet. This will ensure that the sheet will still look consistent as you modify it for your own usage. 

**Note:** It is advised that you do not modify the **Stats** tab components and structure unless you are familiar with CSS (it's more complicated than the other tabs); same goes for the CSS file. Make a backup if you are planning to make huge changes!

Here are some things to take note off when you are styling CSB sheets:

* Foundry by default does not recognize/support CSS sheets. You need to put in the directory and file name manually.
* F5 to refresh every time you modify the CSS sheet to see the changes.
* If you want to modify the CSS file extensively, press F12 to load up the browser developer tool. You can preview the changes on the inspector before changing the CSS. This does require HTML/CSS knowledge and will not be covered in this guide.

Additional references that helps with CSS styling:
 
* https://www.w3schools.com/css/ is a great place to start learning CSS/HTML!
* Want to try a different color scheme? 
   * https://redketchup.io/color-picker is a great color picker! Helpful to figure out the color code.
   * Not too sure what colors to use? Try going through https://lospec.com/palette-list for a list of color palettes that goes well together!

## 1. Figuring out the CSS classes

The styling of the CSB sheet is done by assigning a CSS class (specified in **"fabula-template-sheets.css"**) to a component. You can assign more than one CSS class as long as you separate the classes with a spacing in between. The CSS class field for component is hidden away under **"Advanced configuration"**.

![image](https://github.com/warofexodus89/fabula_ultima_csb/assets/4443200/9a5e3ed5-9cbd-4fdc-9a87-1734fa022b55)

## 2. Example

You've added a new item container under the **"Notes"** tab but it's looking rather off. You will want to apply a CSS class to it so that it looks like the other item containers in the sheet.

https://github.com/warofexodus89/fabula_ultima_csb/assets/4443200/8a28a878-0d6d-4b6c-891f-b2497ff5db94

## 3. Basic CSS reference sheet

You can find the component classes by clicking on them at the template but here are the main classes used in the default template for reference.

![image](https://github.com/warofexodus89/fabula_ultima_csb/assets/4443200/3ca30e08-8563-4859-8091-906eeab25173)
