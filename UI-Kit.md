This page will help you if you didn't use the `--ui-kit=none` option when you created project.

## Commands
* `npm run style` or `ng-afelio style`

## Configuration
In `style` section of ng-afelio configuration file `ng-afelio.json` you have two sub sections:
* `styleUtils` variable/mixin/function file
  * `enable`: put to false if you don't need a this file into your main project
  * `input`: input file to generate the variable file *(relative to `/projects/ui-kit/src`)*
  * `output`: output file *(relative to `/styles`)*
* `files` liste of compiled files from UI Kit
  * `input`: input index file to compile *(relative to `/projects/ui-kit/src`)*
  * `output`: output file *(relative to `/styles`)*
  * `global`: automatically add it into global style file `/src/styles.scss`

### Example
```json
{
  "style": {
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