views -> campgrounds -> 
- landing page **index.ejs**
```html
    <h1>All Campgrounds</h1>
    <ul>
        <% for (let camp of campgrounds) {%>
            <li><%=camp.title%>, <%=camp.location%></li>
        <%}%>
    </ul>
```
- show page **show.ejs**
```html
    <h1><%= campground.title%></h1>
    <h2><%= campground.location%></h2>
<footer>
    <a href="/campgrounds">All campgrounds</a>
</footer>
```
- new page **new.ejs**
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
- group response content together `campground[location]`