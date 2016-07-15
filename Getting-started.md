# Getting started

## Node version

For time being you need to use Node 6.x, that is required for async/await functionality. If you need to manage different version of node use: [nvm](https://github.com/creationix/nvm) or [nvm-windows](https://github.com/coreybutler/nvm-windows).

## NPM packages

Install typescript and typings globally

```
$ npm install -g typescript
$ npm install -g typings
```

Install packages and typings

```
npm install
typings install
``` 

If you do not want to install TypeScript localy create local link

```
npm link typescript
```

## Build code

Run TypeScript compiler and Webpack
```
tsc
webpack
```
or
```
npm run build
```
For developer workflow run TypeScript and Webpack with watch option (in separate terminals)
```
tsc -w
webpack -w
```
## Database

Install recent version of Postgres (tested on 9.5.x)

Create new database for contoso.

Specify correct db settings in app configuration. See [config](https://github.com/yegor-sytnyk/contoso-express/wiki/Configuration) page.

Run seed script, which should create initial database

```
npm run seed
```

## Run

To start app

```
npm start
```

## IDE

The project was developed with WebStorm IDE. Check out [WebStorm Setup](https://github.com/yegor-sytnyk/contoso-express/wiki/WebStrom-Setup) page.  