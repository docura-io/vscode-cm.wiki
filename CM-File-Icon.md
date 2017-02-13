# Installing a CM File icon for Seti Icon Theme
First make sure you have the Seti icon theme selected `F1 -> Preferences: File Icon Theme` and pick Seti

Grab the icon file from [here](http://docura.io/images/cmIcon.png) and put it in `C:\Program Files (x86)\Microsoft VS Code\resources\app\extensions\theme-seti\icons` (or similar path depending on where you installed VSCode)

Edit the `vs-seti-icon-theme.json` in the same folder and make the following 2 changes:

In the "iconDefinitions" section add (Just put it as the first entry):

```json
"_cm": {
  "iconPath": "./cmIcon.png"
},
```

And then in "languageIds" add (again as the first item for easy copy / paste):

```json
"cm": "_cm",
```

Finally do a `F1 > Reload Window` and enjoy your new icon for CM files.