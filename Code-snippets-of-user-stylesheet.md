# Basics

Steps to apply custom user style to TST Bookmarks Subpanel is:

1. Go to `about:config` and set `toolkit.legacyUserProfileCustomizations.stylesheets` to `true`.
2. Go to `about:support` and open the profile folder.
3. Create a folder with the name `chrome`.
4. Create a text file named `userContent.css` under the folder `chrome`.
5. Open the `userContent.css` with any text editor and put following contents:
   
   ```css
   @-moz-document url("moz-extension://<TST Bookmarks Subpanel>/panel/panel.html") {
     /* Put custom style declarations here! */
   }
   ```
6. Go to `about:debugging`.
7. Check `Internal UUID` of TST Bookmarks Subpanel. It may be a string like `59e4a69b-e4b2-4de3-99a5-92ddd6d28e12`.
8. Replace `<TST Bookmarks Subpanel>` in the `userContent.css` to the corresponding UUID you checked at the step 7.
9. Edit the `userContent.css` as you like! Please note that you may need to restart Firefox to apply updated `userContent.css`.

# Code snippets

## Hide some root items

Root items have fixed IDs: `toolbar_____`, `menu________`, `unfiled_____` and `mobile______` as its `data-id` attribute. You can hide needless root items with style declarations like following:

```css
li[data-id="toolbar_____"],
li[data-id="unfiled_____"] {
  display: none;
}
```

## Hide the scrollbar

```css
#content {
  scrollbar-width: none;
}
```

## Apply other color scheme

Here is an example to apply color scheme matching to the [Dark Gold](https://addons.mozilla.org/en-US/firefox/addon/dark-gold/) theme. You can embed arbitrary icons by converting them to [data: URIs](https://dopiaza.org/tools/datauri/index.php).

```css
/* apply custom icon to Tree Style Tab: you need to check the UUID of the Tree Style Tab also. */
@-moz-document url-prefix("moz-extension://<Tree Style Tab UUID>/sidebar/sidebar.html") {
  #subpanel-selector-anchor img[src^="moz-extension://"][src$="/resources/Bookmark.svg"] {
    display: inline-block;
    background: url("data:image/svg+xml,%3Csvg%20width%3D%2216%22%20height%3D%2216%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20xmlns%3Asvg%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%0D%0A%0D%0A%20%3Cg%3E%0D%0A%20%20%3Ctitle%3ELayer%201%3C%2Ftitle%3E%0D%0A%20%20%3Cpath%20id%3D%22svg_1%22%20d%3D%22m15.845%2C6.064a1.1%2C1.1%200%200%200%20-0.845%2C-0.733l-4.089%2C-0.731l-1.926%2C-3.865a1.1%2C1.1%200%200%200%20-1.969%2C0l-1.927%2C3.865l-4.081%2C0.729a1.1%2C1.1%200%200%200%20-0.615%2C1.834l2.927%2C3.147l-0.609%2C4.36a1.1%2C1.1%200%200%200%201.6%2C1.127l3.689%2C-1.924l3.69%2C1.927a1.1%2C1.1%200%200%200%201.6%2C-1.127l-0.61%2C-4.363l2.926%2C-3.146a1.1%2C1.1%200%200%200%200.239%2C-1.1z%22%20fill%3D%22%23ff9603%22%2F%3E%0D%0A%20%3C%2Fg%3E%0D%0A%3C%2Fsvg%3E") no-repeat left / 1em 1em;
    width: 1em;
    height: 1em;
    padding-left: 1em;
  }
}

/* apply custom colors to TST Bookmarks Subpanel */
@-moz-document url("moz-extension://<TST Bookmarks Subpanel UUID>/panel/panel.html") {
  :root {
    --item-bg-color: #252526;
    --item-bg-color-active: #474749;
    --item-bg-color-hover: #5a5a5b;
    --item-text-color: #ff9603;

    background: var(--item-bg-color);
    color: var(--item-text-color);
  }

  #searchbar {
    background: var(--item-bg-color);
  }

  #searchbar:hover {
    border-color: var(--item-text-color);
  }

  #searchbar.active {
    border-color: var(--item-text-color);
  }

  #searchbar::before,
  #searchbox-clear::before  {
    background: var(--item-text-color);
  }

  #searchbox {
    color: var(--item-text-color);
  }

  .row:hover,
  .row:hover * {
    color: var(--item-text-color);
    background: var(--item-bg-color-hover);
  }

  .active > .row,
  .active > .row *,
  .highlighted > .row,
  .highlighted > .row * {
    color: var(--item-text-color);
    background: var(--item-bg-color-active);
  }

  #root.active .active > .row,
  #root.active .active > .row *,
  #root.active .highlighted > .row,
  #root.active .highlighted > .row * {
    color: var(--item-text-color);
    background: var(--item-bg-color-active);
  }

  .twisty::before {
    color: var(--item-text-color);
  }

  .folder.collapsed > .row > .twisty::before {
    color: var(--item-text-color);
  }

  .folder > .row > .label::before {
    background-image: url("data:image/svg+xml,%3Csvg%20width%3D%2216%22%20height%3D%2216%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20xmlns%3Asvg%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cg%3E%3Cpath%20fill%3D%22%23ff9603%22%20id%3D%22svg_1%22%20d%3D%22m14.5%2C3l-7.586%2C0a0.5%2C0.5%200%200%201%20-0.354%2C-0.146l-1.414%2C-1.415a1.491%2C1.491%200%200%200%20-1.06%2C-0.439l-2.586%2C0a1.5%2C1.5%200%200%200%20-1.5%2C1.5l0%2C11a1.5%2C1.5%200%200%200%201.5%2C1.5l13%2C0a1.5%2C1.5%200%200%200%201.5%2C-1.5l0%2C-9a1.5%2C1.5%200%200%200%20-1.5%2C-1.5zm0.5%2C10.5a0.5%2C0.5%200%200%201%20-0.5%2C0.5l-13%2C0a0.5%2C0.5%200%200%201%20-0.5%2C-0.5l0%2C-7.5l14%2C0l0%2C7.5zm-14%2C-1l0%2C-10a0.5%2C0.5%200%200%201%200.5%2C-0.5l2.586%2C0a0.5%2C0.5%200%200%201%200.354%2C0.146l1.414%2C1.415a1.491%2C1.491%200%200%200%201.06%2C0.439l7.586%2C0a0.5%2C0.5%200%200%201%200.5%2C0.5l0%2C0.5l-14%2C7.5z%22%2F%3E%3C%2Fg%3E%3C%2Fsvg%3E") !important;
  }

  .folder[data-id="menu________"] > .row > .label::before {
    background-image: url("data:image/svg+xml,%3Csvg%20width%3D%2216%22%20height%3D%2216%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20xmlns%3Asvg%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cg%3E%3Cpath%20fill%3D%22%23ff9603%22%20id%3D%22svg_2%22%20d%3D%22m3%2C5l0%2C1l2%2C0l0%2C-1l-2%2C0zm0%2C4l2%2C0l0%2C-1l-2%2C0l0%2C1zm0%2C3l2%2C0l0%2C-1l-2%2C0l0%2C1z%22%2F%3E%3Cpath%20fill%3D%22%23ff9603%22%20id%3D%22svg_3%22%20d%3D%22m6%2C5l0%2C1l7%2C0l0%2C-1l-7%2C0zm6%2C3l-6%2C0l0%2C1l6%2C0l0%2C-1zm-6%2C4l7%2C0l0%2C-1l-7%2C0l0%2C1z%22%2F%3E%3Cpath%20fill%3D%22%23ff9603%22%20id%3D%22svg_4%22%20d%3D%22m7%2C2l0%2C-1l-6%2C0l0%2C1l0%2C1l0%2C11c0%2C0.5%200.5%2C1%201%2C1l12%2C0c0.5%2C0%201%2C-0.5%201%2C-1l0%2C-12l-8%2C0zm6.5%2C12l-11%2C0c-0.3%2C0%20-0.5%2C-0.2%20-0.5%2C-0.5l0%2C-10.5l12%2C0l0%2C10.5c0%2C0.3%20-0.2%2C0.5%20-0.5%2C0.5z%22%2F%3E%3C%2Fg%3E%3C%2Fsvg%3E") !important;
  }
}
```
