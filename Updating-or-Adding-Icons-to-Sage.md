When new icons are needed use the following process:

1. Work with Design to obtain an updated set of font files
* Design will create a zip file including all new versions of the `Sage.eot`, `Sage.svg`, `Sage.ttf`, and `Sage.woff` files
2. Place the icon files in the `app/packages/sage-assets/lib/fonts/sage` folder, overriding existing files.
* Identify new `<glyph>` additions in `./packages/sage-assets/lib/fonts/sage/Sage.svg`
3. Locate the `demo.html` file in the zip folder. This will list the unicode values
4. Add corresponding icon alias and unicode pairings in `./packages/sage-assets/lib/stylesheets/tokens/_icon.scss` matching the existing enrties.
5. Add these same new icon aliases in `./docs/lib/sage_rails/app/sage_components/sage_tokens.rb`. 
6. Confirm that all icons and any new or revised ones appear in the [docs site under Design > Icons](https://sage-design-system.kajabi.com/pages/design/icon).
7. Add these also in `./packages/sage-react/lib/configs/tokens/icons.js`.
8. Confirm these changes are reflected in [Storybook under the Icon component](https://sage-lib-storybook.herokuapp.com/?path=/docs/sage-icon--default) by changing the `icon` prop to new or revised settings.
