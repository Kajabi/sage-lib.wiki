When new icons are needed use the following process:

1. Work with Design to obtain an updated set of fonts and place them in the `app/packages/sage-assets/lib/fonts/sage` folder, replacing the existing `Sage.eot`, `Sage.svg`, `Sage.ttf`, and `Sage.woff` files there.
2. Identify new new `<glyph>` additions in `./packages/sage-assets/lib/fonts/sage/Sage.svg`.
3. Add corresponding icon alias and unicode pairings in `./packages/sage-assets/lib/stylesheets/tokens/_icon.scss` matching the existing enrties.
4.Add these same new icon aliases in `./docs/lib/sage_rails/app/sage_components/sage_tokens.rb`. Confirm that all icons and any new or revised ones appear in the docs site under Design > Icons.
5. Add these also in `./packages/sage-react/lib/configs/tokens/icons.js`. Confirm these changes are reflected in Storybook under the Icon component by changing the `icon` prop to new or revised settings.
