- `app.js`

```js
const mongoose = require ('mongoose');
const Campground = require ('./models/campground') //see code below

mongoose.connect('mongodb://localhost:27017/yelp-camp');

const db = mongoose.connection;
db.on("error", console.error.bind(console, "connection error"));
db.once("open", () =>{
    console.log("Database connected");
})

//test db connection before seeding
app.get('/makecamp', async (req, res) =>{
    const camp = new Campground({
        title: 'My backyard',
        description: 'Cheap camping'
    })
    await camp.save();
    res.send(camp);
})
```

- `campground.js`

```js
const mongoose = require('mongoose');
const Schema = mongoose.Schema;

const CampgroundSchema = new Schema({
    title: String,
    price: String,
    description: String,
    location: String
    //there can be multiple reviews per campground -> 
    //create their own model and only store the object id 
    reviews: [{
        type: Schema.Types.ObjectId,
        ref: 'Review'
    }]
})

module.exports = mongoose.model('Campground', CampgroundSchema);
```