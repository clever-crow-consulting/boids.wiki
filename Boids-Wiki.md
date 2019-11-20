Welcome to the boids wiki!

# Notes

Upstream project is:
https://github.com/hughsk/boids

## Project directory
```
(boids) [330]ddye@corax:boids
$ pwd
/Users/ddye/Projects/boids
```

## Build with Browserify

Switcheroo the package.json* files:
```
package.json{,_electron}
package.json{_og,}
```
Re-build the `main.js` file:
```
(boids) [330]ddye@corax:boids
$ npm install boids
```

## Run in Electron

Switcheroo the package.json* files (if needed).  The one for electron contains:
```
  "main": "main.js",
  ...
  "scripts": {
    "start": "electron ."
```
Run:
```
(boids) [331]ddye@corax:boids
$ npm start

> boids@1.0.0 start /Users/ddye/Projects/boids
> electron .
```

![Screen Shot 2019-05-18 at 12 02 55 PM](https://user-images.githubusercontent.com/121151/57972187-0d1a5c80-7965-11e9-8d16-a65722201d1c.png)