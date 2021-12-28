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
```