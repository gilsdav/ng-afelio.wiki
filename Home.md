Welcome to the ng-afelio wiki!

[Release notes](https://github.com/gilsdav/ng-afelio/releases)

# Installation
`npm install -g ng-afelio`

Try this if you have dependency permission error:

`npm install -g ng-afelio --unsafe-perm=true`

Try this command if you have macos permission error:

`sudo npm install -g ng-afelio --unsafe-perm=true`

## Update

* By project: `npm install --save-dev ng-afelio@latest`
* Global instance: `npm install -g ng-afelio@latest`

# Usage
For help use `--help` option.

You can use it on root command (`ng-afelio --help`) and on sub commands (`ng-afelio new --help`).

You can use Angular CLI options in all overriden commands using `--ng="..."`.
You muse use the full option name and `=` char if the option has value. (Example: `ng afelio serve --ng="-open --host=myhostname.com"`)

### Plugin
Tu use a plugin add in your ng-afelio.json file a plugin section:

`
"plugins": {
        "repos": [
            {
                "name": your_internal_plugin_name,  \n
                "token": a_gitlab_token,  
                "type": "gitlab", // not yet github implementation  
                "url": "http://PROJECT_REPO/api/v4/projects/NAME_SPACE%2FPROJECT_NAME" // ex: "http://gitlab.codefactory1.afelio.be/api/v4/projects/front-libraries%2Fadvanced-search"  
            }
        ]
    }
            }
        ]
    }
`
## Content
* [Create new project](https://github.com/gilsdav/ng-afelio/wiki/Create-new-project-(ng-afelio-new))
* [Serve site](https://github.com/gilsdav/ng-afelio/wiki/Serve-site-(ng-afelio-serve,-uiServe,-start))
* [Build application](https://github.com/gilsdav/ng-afelio/wiki/Build-Package-application-(ng-afelio-build))
* [UI Kit](https://github.com/gilsdav/ng-afelio/wiki/UI-Kit)
* [Mocking](https://github.com/gilsdav/ng-afelio/wiki/Mocking)
* [Swagger / Open-API](https://github.com/gilsdav/ng-afelio/wiki/Swagger---Open-API-(ng-afelio-api))
* [Schematics](https://github.com/gilsdav/ng-afelio/wiki/Schematics-(ng-afelio-generate))