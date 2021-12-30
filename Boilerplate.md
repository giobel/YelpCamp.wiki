- use ejs-mate to define boiler plates to insert in our views

```js
const ejsMate = require('ejs-mate');
app.engine('ejs', ejsMate);
```

- create a folder **layouts** and a **boilerplate.ejs**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BoilerPlate</title>
</head>
<body>
    
    <%- body %>
    
</body>
</html>
```

- to use the boilerplate

```html
<% layout('layouts/boilerplate') %>
    <h1>All Campgrounds</h1>
    <div>
        <a href="/campgrounds/new">Add Campground</a>
    </div>
    <ul>
        <% for (let camp of campgrounds) {%>
            <li><a href="/campgrounds/<%=camp._id%>"><%=camp.title%></a></li>
        <%}%>
    </ul>
```