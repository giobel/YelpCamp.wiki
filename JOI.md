- Install [Joi](https://joi.dev/api/?v=17.5.0) data validator package

- Create a validation schema

```js
const Joi = require('joi');

module.exports.campgroundValidationSchema = Joi.object({
    campground: Joi.object({
        title: Joi.string().required(),
        price: Joi.number().required().min(0),
        image: Joi.string().required(),
        location : Joi.string().required()
    }).required()
})
```

- Import the module in the main app `const {campgroundValidationSchema} = require('./schema')`

- Create a middleware function

```js
    const validateCampground = (req, res, next) =>{
    const {error} = campgroundValidationSchema.validate(req.body)
    
    if (error){
        const msg = error.details.map(el => el.message).join(',');
        throw new ExpressError(msg, 400);
    }
    else{
        next();
    }
}
```

- Apply the middleware where needed (new and edit routes):

```js
app.post('/campgrounds', validateCampground, catchAsync(async(req, res,next)=>{
    const campground = new Campground(req.body.campground);
    await campground.save();
    res.redirect(`/campgrounds/${campground._id}`);    
}))
```
