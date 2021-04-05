When new icons are needed use the following process:

1. Work with Design to obtain an updated set of fonts and place them in the `app/packages/sage-assets/lib/fonts/sage` folder, replacing the existing `Sage.eot`, `Sage.svg`, `Sage.ttf`, and `Sage.woff` files there.

2. Add the new icons to the icon token map:

    - Open `app/sage-assets/lib/fonts/sage/Sage.svg` and `app/sage-assets/lib/stylesheets/tokens/_icon.scss`
    - Look in `Sage.svg` for the new `<glyph>` additions and add corresponding entries in the `$sage-icons` map in `_icon.scss`: Match the `glyph-name` and `unicode` attributes from `Sage.svg` to the format already in place in `_icons.scss`.

3. Add corresponding entries for new or changed items in the documentation site through `docs/app/views/pages/icon.html.erb` following the format in place there. Confirm that the new icons appear as expected in the Icons page in the browser.
4. Add corresponding entries for new or changed items in the React component package through `packages/sage-react/lib/configs/tokens/icons.js` following the format in place there. Confirm that the new icons appear as expected in Storybook under the Icon component's dropdown for the `icon` prop.
