# Configuration

## Server side

### Package

Package: "config". There are a few good alternatives like "nconf".

[Github Repository](https://github.com/lorenwest/node-config)

### Usage details 

Configuration files located in /data/config folder. 

Default config values are in default.json file, you can override values locally or on the server with local.json file, which is excluded from a git repo, so you will not accidentally commit your local settings.

Configuration wrapped with custom module /server/config.js. That allows to use custom configuration folder location and gives validation and autocomplete.   

## Client side

Client side does not use that many config values and those values are stored in server-side configuration. There is a hidden input field in main server view layout with client config JSON. There is a helper /client/helpers/clientConfig wich provides client config values.

## Some config values explained

app.isDevLocal: boolean - specifies if environment is local development (that change number of things: show detailed errors, generate source maps, etc)

app.logErrors: boolean - logs some errors if true (more in error handling)

app.rootUrl: string - full App url, used to generate links in emails, auth and other places
