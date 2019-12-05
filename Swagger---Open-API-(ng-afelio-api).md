Basic command:

`ng-afelio api [http://mySwaggerJsonOrYamlFile]`

Options:
* `--name`: name of the generated api module _(default is "api")_
* `--api-version`: version of swagger/open api (2 or 3)
* `--api-key`: api key to have access to private/secure swagger file
* `--regenerate`: regenerate instead of generate an api using "name"
* `--extract`: save a json file in "assets" folder _(already done on `--api-key` usage)_
* `--proxy`: proxy path configuration to get swagger file