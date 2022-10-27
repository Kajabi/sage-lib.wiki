## Gather Font Files

1. Partner with Design to obtain an updated set of font files.
  
    * Design will create a zip file including all new versions of the `Sage.eot`, `Sage.svg`, `Sage.ttf`, and `Sage.woff` files.

2. Send the new font files to the Sage team in [#sage-support](https://kajabi.slack.com/archives/C01A424HY8Y).

    * These files must be uploaded to the CDN for any icon changes to take effect. 
    * Note that the font names are **case sensitive**. The expected format is initial caps (`Sage.woff`)

## Update the Unicode List
The Unicode list acts as a map for our design system to navigate the font files, providing unique names for each [glyph](https://fonts.google.com/knowledge/glossary/glyph) in the font. When adding or modifying icons, we must also revise the Unicode list for the system to recognize and display the updated entries.

Our recommended method to update the Unicode list is by reformatting the `style.css` entries included in the zip file provided by Design. The steps below walk through this process:

1. Open `style.css` file contained in the `.zip` file.

    |  Screenshot  |
    |--------|
    |![Screen Shot 2022-03-03 at 1 42 56 PM](https://user-images.githubusercontent.com/1175111/156661887-50bc3780-e98f-4914-9ae5-e804ba6a555d.png)|


2. Delete `@font-face` and `.icon-sage` from `style.css` file. Approx line 1-27.

    |  Screenshot  |
    |--------|
    |![Screen Shot 2022-03-03 at 1 44 56 PM](https://user-images.githubusercontent.com/1175111/156661998-d1037f8c-c221-4166-ba65-fcfd29d349c2.png)|


3. Find/replace to remove `.icon-` from all properties

    **FIND**
    ```
    .icon-
    ```
    **REPLACE:**
    ```
     
    ```

    |  Screenshot  |
    |--------|
    |![Screen Shot 2022-03-03 at 1 45 48 PM](https://user-images.githubusercontent.com/1175111/156662334-ebe0723a-0672-4d13-80ae-6f8ee53cc5c1.png)|


4. Find/replace to update `before {content: "\` to `unicode(`

    **FIND**
    ```
    before {
      content: "\
    ```
    **REPLACE:**
    Note: unicode includes a space before
    ```
     unicode(
    ```


    |  Screenshot  |
    |--------|
    |![Screen Shot 2022-03-03 at 1 46 21 PM](https://user-images.githubusercontent.com/1175111/156662533-80dcff17-9b11-4116-9c83-0c40af1f36c9.png)|


5. Find/replace to update `";}` to `),`

    **FIND**
    ```
    ";
    }
    ```
    **REPLACE:**
    ```
    ),
    ```

    |  Screenshot  |
    |--------|
    |![Screen Shot 2022-03-03 at 1 46 55 PM](https://user-images.githubusercontent.com/1175111/156662633-edf13695-98a1-457b-b2fe-4da472ffe486.png)|



6. Remove any Calendly items from the list
 
   |  Screenshot  |
   |--------|
   |![Screen Shot 2022-03-03 at 1 47 34 PM](https://user-images.githubusercontent.com/1175111/156665790-45a091aa-268b-48f4-a095-155838883357.png)|

7. **IMPORTANT** Add a `null` entry for an "empty" icon
```
"null": "",
```

8. You should now have the new list and can copy/paste it into `packages/sage-assets/lib/stylesheets/tokens/_icon.scss`.

   |  Screenshot  |
   |--------|
   |![Screen Shot 2022-03-03 at 1 48 29 PM](https://user-images.githubusercontent.com/1175111/156665856-069dea83-2a92-45e1-97dd-e00e6f4b23c4.png)|


## Update CDN Variable:
When generating a new icon set, the updated font files must be uploaded to a new directory on the CDN. Once complete, the `$-icon-font-cdn-version` variable should be updated to match the new directory's name.

1. Confirm the new directory has been created on the CDN. [Check with the #sage-support team](https://kajabi.slack.com/archives/C01A424HY8Y) if you are unable to access the CDN.
2. Open `packages/sage-assets/lib/stylesheets/components/_icon.scss`.
3. Update `$-icon-font-cdn-version` to match the new CDN directory name.

**NOTE**: Once the new files are in place and the CDN version is updated, check the dev tools network panel to verify the fonts are being loaded from the new directory.

|  Network Panel  |
|--------|
|![Screen Shot 2022-03-03 at 3 15 21 PM](https://user-images.githubusercontent.com/1175111/156669086-17e54267-ea69-461b-94c4-22d88005d8a7.png)|

## Update Sage Tokens:
### Rails
1. Add the new icon aliases to `./docs/lib/sage_rails/app/sage_tokens.rb` in the `ICONS` array.
2. Confirm that all icons, whether new or revised, appear in the [docs site under Foundations > Icons](http://localhost:4000/pages/foundations/icon).

### React
1. Add the new icon aliases to `./packages/sage-react/lib/configs/tokens/icons.js` in the `TOKENS_ICONS` object.
2. Verify changes are reflected in Storybook using the [Icon component](http://localhost:4100/?path=/story/sage-icon--default) to change the `icon` prop to new or revised settings.
