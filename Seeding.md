Dummy data stored locally, useful to test database connection. 
- create a *seeds* folder and 2 data files:

```js
//cities.js
module.exports = [
    {
        city: "New York",
        growth_from_2000_to_2013: "4.8%",
        latitude: 40.7127837,
        longitude: -74.0059413,
        population: "8405837",
        rank: "1",
        state: "New York",
    },
    {
        city: "Los Angeles",
        growth_from_2000_to_2013: "4.8%",
        latitude: 34.0522342,
        longitude: -118.2436849,
        population: "3884307",
        rank: "2",
        state: "California",
    },
...

//seedHelpers.js
module.exports.descriptors = [
    'Forest',
    'Ancient',
    ...
]

module.exports.places = [
    'Flats',
    'Village',
    ...
]
```

- create and *index* file to populate the database

```js
const mongoose = require ('mongoose');
const Campground = require ('../models/campground')
const cities = require('./cities')
const {places, descriptors} = require('./seedHelpers')

mongoose.connect('mongodb://localhost:27017/yelp-camp');

const db = mongoose.connection;
db.on("error", console.error.bind(console, "connection error"));
db.once("open", () =>{
    console.log("Database connected");
});

const sample = array =>  array[Math.floor(Math.random() * array.length)];

//clean db
const seedDB = async() =>{
    await Campground.deleteMany({});
    for (let i=0; i<50; i++){
        const rand1000 = Math.floor(Math.random() * 1000);
        const camp = new Campground({
            title: `${sample(places)} ${sample(descriptors)}`,
            location: `${cities[rand1000].city}, ${cities[rand1000].state}`
        })
        await camp.save();
    }
}

seedDB().then(() =>{
    mongoose.connection.close();
});
```
- run this file only to insert data in the db
`node seeds/index.js`