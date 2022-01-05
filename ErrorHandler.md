- use a function (*catchAsync*) to catch errors and validate data from backend:

```js
const ExpressError = require('./utils/ExpressError')
const catchAsync = require('./utils/catchAsync')

app.post('/campgrounds', catchAsync(async(req, res,next)=>{
    if (!req.body.campground) throw new ExpressError("Invalid campground data", 400);
    const campground = new Campground(req.body.campground);
    await campground.save();
    res.redirect(`/campgrounds/${campground._id}`);    
}))

app.all('*',(req, res, next)=>{
    next(new ExpressError('Page not found', 404))
})

app.use((err, req, res, next)=>{
    const {status = 500, message = 'Something wrong'} = err;
    res.status(status).send(message)
})

```

- utils:

```js
module.exports = func =>{
    return (req, res, next) =>{
        func(req, res, next).catch(next);
    }
}
```

```js
class ExpressError extends Error{
    constructor (message, status){
        super(); //call the error constructor
        this.message = message;
        this.status = status;
    }
}

module.exports = ExpressError;
```

