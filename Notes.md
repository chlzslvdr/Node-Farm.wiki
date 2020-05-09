# Introduction to NodeJS

### What is NodeJS?
NodeJS is a Javascript runtime built on google's open-source V8 Javascript Engine.

### How to run a NodeJS app on terminal:
```
node index.js        // node + filename
```
or
```
nodemon             // To automatically reload when file is saved
```

### Reading and Writing Files
```javascript
const fs = require('fs');

// If we do not return anything like 'utf-8, it will return a buffer
// fs.readFileSync( path, options )
const textIn = fs.readFileSync('./txt/input.txt', 'utf-8');
console.log(textIn);
```

```javascript
const textOut = `This is what we know about the avocado: ${textIn}.\nCreated on${Date.now()}`;

// Will create a output.txt file
// fs.writeFileSync( file, data, options )
fs.writeFileSync('./txt/output.txt', textOut);
console.log('File is written');
```