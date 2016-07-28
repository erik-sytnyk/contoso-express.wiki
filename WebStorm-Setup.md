## WebStorm settings

* Language & Frameworks / JavaScript:
 
  JS version = JSX Harmony

* Language & Frameworks / TypeScript:

  Enable TS compiler = checked

  Compile version = bundled/custom

  Use tsconfig.json = checked

* Language & Frameworks / TypeScript / TSLint:

  Enable = checked

  Configuration File = default value from dropdown

* Exclude directories:

  build

  node_modules

  typings/globals

  typings/modules

  client/typings

## Create typings link for client

That is required for WS to compile client code into /build/client_full

You have to create link to typings folder in /client folder

run
> $ node build/server/tasks/typingsSymLink.js

or alternatively on Windows

> $ mklink /D client\typings typings

make sure you run console with admin rights

## Run configurations

* Run (build/server/startServer.js)
* Optionally: Seed DB (build/tasks/syncDb.js)


  