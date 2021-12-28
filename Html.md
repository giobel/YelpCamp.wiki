views -> campgrounds -> 
- landing page **index.ejs**
```html
    <h1>All Campgrounds</h1>
    <div>
        <a href="/campgrounds/new">Add Campground</a>
    </div>
    <ul>
        <% for (let camp of campgrounds) {%>
            <li><%=camp.title%>, <%=camp.location%></li>
        <%}%>
    </ul>
```
- **show** page
```html
    <h1><%= campground.title%></h1>
    <h2><%= campground.location%></h2>
<footer>
    <a href="/campgrounds">All campgrounds</a>
</footer>
```
- **new** page
```html
    <form action="/campgrounds" method="POST">
        <div>
         <label for="title">Title</label>
         <input type="text" id="title" name="campground[title]">
         <label for="location">Location</label>
         <input type="text" id="location" name="campground[location]">
        </div>
        <button>Add Campground</button>
    </form>
    <a href="/campgrounds">Back</a>
```
- Group response content together `campground[location]`
- **edit** page
```html
    <form action="/campgrounds/<%=campground._id%>/?_method=PUT" method="POST">
        <div>
            <label for="title">Title</label>
            <input type="text" id="title" 
                    name="campground[title]"
                    value="<%=campground.title%>">
            <label for="location">Location</label>
            <input type="text" id="location" 
                    name="campground[location]"
                    value="<%=campground.location%>">
        </div>
        <button>Update Campground</button>
    </form>
    <a href="/campgrounds/<%=campground._id%>">Back to Campground</a>
```
-**delete** button in show page
```html
        <form action="/campgrounds/<%=campground._id%>/?_method=DELETE" 
              method="POST">
            <button>Delete</button>
        </form>
```