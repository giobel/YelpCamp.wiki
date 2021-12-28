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