## Custom theme with Element-UI SCSS Variables

VRCX supports using Element-UI's built-in SCSS variables for custom themes.

### Theme Definition

The theme definition file lives at:

`src/shared/constants/theme.js`

Inside that file, each theme entry has these properties:

- **cssFile**  
  The name of the SCSS file you are developing

- **requiresDarkBase**  
  A boolean that indicates whether your theme is built on top of VRCX's own dark theme (not recommended).

- **isDark**  
  A boolean that determines whether the external program's title bar and other UI elements use a dark or light mode.

- **name**  
  The key for your theme's display name. You must add a corresponding entry in i18n.json.

```js
// example snippet from src/shared/constants/theme.js
{
  cssFile: 'theme.myCustomTheme.scss',
  requiresDarkBase: false,
  isDark: false,
  name: 'my_custom_theme'
}
```

### Override SCSS Variables in Your Theme

In your custom SCSS file (for example `src/assets/scss/themes/theme.myCustomTheme.scss`), first override any Element-UI variables you need, then import the full Element-UI stylesheet:

```scss
// src/assets/scss/themes/theme.myCustomTheme.scss

/* 1. Override theme color */
$--color-primary: teal;

/* 2. Specify icon font path (required) */
$--font-path: "~element-ui/lib/theme-chalk/fonts";

/* 3. Pull in all Element-UI styles */
@import "~element-ui/packages/theme-chalk/src/index";

/* 4. Add your own styles (optional) */
```

### Adding Your SCSS Entry

After you finish your SCSS file, open your `webpack.config.js` and add it under the entry section:

```js
// webpack.config.js
  entry: {
    // …other entries…
    'theme.myCustomTheme': `${themeBasePath}theme.myCustomTheme.scss`,
  },
  // …rest of config…
```

### Important Notes

VRCX's CSS is deeply nested, with multiple layers of overrides. Changes in upstream files (for example, `app.scss`) may affect your custom theme unexpectedly.

### Reference

You can find the Element-UI SCSS variable names here:

- [Element Chalk Variables](https://github.com/ElementUI/theme-chalk/blob/master/src/common/var.scss)

And for more details on building a custom Element-UI theme, see the official guide:

- [Element UI Custom Theme](https://element.eleme.io/#/en-US/component/custom-theme)

## Custom theme with `custom.css`

To install a theme place `custom.css` into your `%AppData%\VRCX` folder then press `Shift + Alt + R`.

Most of these themes are now included by default in `Settings -> Appearance -> Theme`, themes may become broken over time due to VRCX updates.

[Dark Vanilla](https://github.com/MintLily/Dark-Vanilla/tree/main/VRCX) by [MintLily](https://github.com/MintLily)
![dark-vanilla](https://user-images.githubusercontent.com/11171153/190136499-13ab2fe3-9fed-4b45-a764-e8665993d994.png)

[Pink Theme](https://github.com/kamiya10/VRCX-theme/tree/main/pink) by [Kamiya](https://github.com/kamiya10)
![pink-theme](https://user-images.githubusercontent.com/11171153/190136121-4d6ba6e5-4a04-43b2-8264-0325c858f2d8.png)

[Material 3](https://github.com/kamiya10/VRCX-theme/tree/main/m3) by [Kamiya](https://github.com/kamiya10)
![material-3](https://user-images.githubusercontent.com/11171153/190136730-65268fac-1dab-4528-813c-b4d5e5e86f7d.png)

[Background Theme](https://github.com/kamiya10/VRCX-theme/tree/main/bg) by [Kamiya](https://github.com/kamiya10)
![background-theme](https://github.com/kamiya10/VRCX-theme/blob/main/bg/feed.png)

[Source VGUI](https://github.com/information-redacted/vrcx-vgui) by [information-redacted](https://github.com/information-redacted)
![vgui](https://i.imgur.com/0oRiJbG.png)
