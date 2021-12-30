- Update the db model to include image url and description

```js
const CampgroundSchema = new Schema({
    title: String,
    image: String,
    price: Number,
    description: String,
    location: String
})
```

- Generate random images url 

```js
const seedDB = async() =>{
    await Campground.deleteMany({});
    for (let i=0; i<50; i++){
        const rand1000 = Math.floor(Math.random() * 1000);
        const price = Math.floor(Math.random()*20)+10;
        const camp = new Campground({
            title: `${sample(places)} ${sample(descriptors)}`,
            location: `${cities[rand1000].city}, ${cities[rand1000].state}`,
            image: 'https://source.unsplash.com/collection/483251',
            description: 'Lorem ipsum dolor sit amet, est laborum.',
            price: price
        })
        await camp.save();
    }
}
```

- populate the database `node seeds/index.js`

- update **show.ejs** to display image and description

```html
    <h1><%= campground.title%></h1>
    <h2><%= campground.location%></h2>
    <img src="<%= campground.image%>" alt="">
    <p><%= campground.description%></p>
```