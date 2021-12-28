* in empty folder run `npm init -y`

* then install `npm i express mongoose ejs`

* create `.gitignore` file and add `node_modules/`
* create *views* folder and *home.ejs* file
* add `app.js` file 

```js
const express = require ('express');
const app = express();
const path = require('path')

app.set('view engine', 'ejs');
app.set('views', path.join(__dirname, '/views'))

app.get('/', (req, res) =>{
    //res.send("Hello from me")
    res.render('home.ejs')
})

app.listen(3000, () =>{
    console.log('Listening on port 3000')
})
```