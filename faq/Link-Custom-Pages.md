## How to add my own links to the shop menus

When you want to add a link to the existing shop menus you need to create a topic that has to be rendered a widget within the admin area **SmartStore.NET Admin->CMS->Topics->New**. Don't forget to check the option **Render as HTML widget**. Don't check **Add wrapper around content**. 

You have got four options to place your link. Enter at least one of the following widget-zones to the input field for **Widget zone** 

- infoblock_before
- infoblock_after
- header_menu_before
- header_menu_after

As the menus in SmartStore.NET are always rendered as `ul` elements and the links are wrapped with `li` tags you need to create your HTML code according to this structure. 

Example:
```html
<li><a href="#">My Link</a></li>
```
