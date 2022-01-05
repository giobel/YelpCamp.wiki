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
    const {status = 500} = err;
    if (!err.message) err.message = 'Something wrong';
    res.status(status).render('error', {err})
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

- ejs template

```html
<% layout('layouts/boilerplate') %>

<div class="alert alert-danger" role="alert">
    <h4 class="alert-heading"><%= err.message %></h4>
    <p><%= err.stack %></p>
    
  </div>
```
