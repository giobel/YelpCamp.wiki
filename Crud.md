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