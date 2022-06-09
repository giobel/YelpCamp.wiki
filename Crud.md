- **require**

```js
const express = require ('express');
const app = express();
const path = require('path')
const mongoose = require ('mongoose');
const Campground = require ('./models/campground')
const methodOverride = require('method-override');
const morgan = require('morgan');
const ejsMate = require('ejs-mate');
const ExpressError = require('./utils/ExpressError')
const catchAsync = require('./utils/catchAsync')
const {campgroundValidationSchema} = require('./schema');
const Review = require('./models/review');
```

- **landing** page
```js
app.get('/campgrounds', async (req, res)=>{
    const campgrounds = await Campground.find();
    res.render('campgrounds/index',{campgrounds})
})
```
- **show** page
```js
app.get('/campgrounds/:id', async (req, res)=>{
    const {id} = req.params;
    const campground = await Campground.findById(id);
    res.render('campgrounds/show',{campground});
})
```
- **new** page
```js
//parse the req.body
app.use(express.urlencoded({extended:true}))

//to be added before the show page or won't work
app.get('/campgrounds/new', (req, res)=>{
    res.render('campgrounds/new')
})

app.post('/campgrounds', async(req, res)=>{
    const campground = new Campground(req.body.campground);
    await campground.save();
    res.redirect(`/campgrounds/${campground._id}`);
})
```
- **edit** page
```js
const methodOverride = require('method-override');
app.use(methodOverride('_method'));

app.get('/campgrounds/:id/edit', async (req, res)=>{
    const {id} = req.params;
    const campground = await Campground.findById(id);
    res.render('campgrounds/edit',{campground});
})

app.put('/campgrounds/:id/', async (req, res)=>{
    const {id} = req.params;
    const campground = await Campground.findByIdAndUpdate(id, {...req.body.campground})
    res.redirect(`/campgrounds/${campground._id}`)
})
```

- **delete** button

```js
app.delete('/campgrounds/:id', async (req, res)=>{
    const {id} = req.params;
    await Campground.findByIdAndDelete(id);
    res.redirect('/campgrounds');
})
```

- **Submit Review**

```js
app.post('/campgrounds/:id/reviews', catchAsync(async (req, res)=>{
    const campground = await Campground.findById(req.params.id);
    const review = new Review(req.body.review);
    campground.reviews.push(review);
    await review.save();
    await campground.save();
    res.redirect(`/campgrounds/${campground._id}`);
}))
```