- landing page
```js
app.get('/campgrounds', async (req, res)=>{
    const campgrounds = await Campground.find();
    res.render('campgrounds/index',{campgrounds})
})
```