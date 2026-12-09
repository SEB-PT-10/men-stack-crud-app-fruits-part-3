<h1>
  <span class="headline">Fruits - Part 3</span>
  <span class="subhead">Delete a Fruit</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to use method override to send a DELETE request and remove a document.

## Problem: We need a way to remove a fruit

The RESTful route for deleting one fruit is `DELETE /fruits/:fruitId`. Our HTML forms support GET and POST requests, but not DELETE or PUT directly. We can use a middleware package called `method-override` to tell Express to treat a POST as a DELETE or PUT.

Stop nodemon with Ctrl+C:

```bash
npm i method-override
```

Near the other imports, add:

```js
const methodOverride = require('method-override');
```

Below `app.use(express.urlencoded({ extended: false }));` and above all routes, add:

```js
app.use(methodOverride('_method'));
```

Add the form in `show.ejs` before the Back link:

```html
<form action="/fruits/<%= fruit._id %>?_method=DELETE" method="POST">
  <button class="delete-button" type="submit">Delete Fruit</button>
</form>
```

The browser actually sends POST. The `_method=DELETE` query parameter tells the middleware to change the method that Express uses for routing. We do not need inputs: the fruit ID is already in the URL.

Add a temporary route to verify that the button reaches it:

```js
app.delete('/fruits/:fruitId', (req, res) => {
  res.send('Delete fruit: ' + req.params.fruitId);
});
```

Run `nodemon server.js` again and click Delete. The ID should appear, but the fruit should still exist. Now replace the route:

```js
app.delete('/fruits/:fruitId', async (req, res) => {
  await Fruit.findByIdAndDelete(req.params.fruitId);
  res.redirect('/fruits');
});
```

Add a visual warning to `public/style.css`:

```css
.delete-button {
  background: #a33131;
}
```

🎓 **You Do:** Create a fruit just for testing. Delete it and verify it disappears from both the Index and Compass. Why shouldn't a normal GET link delete a fruit? In a task app, when might we delete a record?
