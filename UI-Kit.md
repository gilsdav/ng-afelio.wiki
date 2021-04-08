This page will help you if you didn't use the `--ui-kit=none` option when you created project.

## Commands
* `npm run style` or `ng-afelio style`

## Configuration
In `style` section of ng-afelio configuration file `ng-afelio.json` you have two sub sections:
* `styleUtils` variable/mixin/function file
  * `enable`: put to false if you don't need a this file into your main project
  * `input`: input file to generate the variable file *(relative to `{baseInputDirectory}/src`)*
  * `output`: output file *(relative to `{baseInputDirectory}`)*
* `files` liste of compiled files from UI Kit
  * `input`: input index file to compile *(relative to `{baseInputDirectory}/src`)*
  * `output`: output file *(relative to `{baseInputDirectory}`)*
  * `global`: automatically add it into global style file `/src/styles.scss`

You can find these more advanced configuration too (in `style` section):
* `baseInputDirectory`: input directory *(relative to the `ng-afelio.json` and `/src` is automatically added at the end)* (**default: "./projects/ui-kit"**)
* `baseOutputDirectory`: output directory *(relative to `baseInputDirectory`)* (**default: "../../styles"**)
* `addUiKitAssets`: must add ui-kit assets to default project (**default: true**)
* `addAngularStyleShortcut`: must add style shortcut to default project to avoid relative imports (**defaul: true**)

### Example
```json
{
  "style": {
    "baseInputDirectory": "./projects/ui-kit",
    "baseOutputDirectory": "../../styles",
    "addUiKitAssets": true,
    "addAngularStyleShortcut": true,
    "styleUtils": {
      "enable": true,
      "input": "styles.scss",
      "output": "style-utils.scss"
    },
    "files": [
      {
        "input": "styles.scss",
        "output": "main.scss",
        "global": true
      }
    ]
  }
}
```