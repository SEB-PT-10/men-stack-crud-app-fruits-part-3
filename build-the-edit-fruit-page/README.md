<h1>
  <span class="headline">Fruits - Part 3</span>
  <span class="subhead">Build the Edit Fruit Page</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to render a form with the existing values from a single document.

## Problem: We want to correct a fruit without deleting and recreating it

We need two routes again, just like New and Create: one to display the form, another to receive the submission. Add an Edit link to `show.ejs` before the Delete form:

```html
<a href="/fruits/<%= fruit._id %>/edit">Edit Fruit</a>
```

Add the **Edit** route:

```js
app.get('/fruits/:fruitId/edit', async (req, res) => {
  const fruit = await Fruit.findById(req.params.fruitId);
  res.render('fruits/edit.ejs', { fruit: fruit });
});
```

This is almost identical to Show. Instead of showing the values as text, we put them into form inputs.

```bash
touch views/fruits/edit.ejs
```

Copy the entire `new.ejs` file into `edit.ejs`. Change the title and heading to Edit Fruit, then replace the form with:

```html
<form action="/fruits/<%= fruit._id %>?_method=PUT" method="POST">
  <label for="name">Fruit name:</label>
  <input type="text" id="name" name="name" value="<%= fruit.name %>" required>

  <label for="image">Image URL:</label>
  <input type="url" id="image" name="image" value="<%= fruit.image %>" required>

  <div>
    <input type="checkbox" id="is-ready" name="isReadyToEat" <% if (fruit.isReadyToEat) { %>checked<% } %>>
    <label for="is-ready">Ready to eat?</label>
  </div>

  <button type="submit">Save Changes</button>
</form>
```

`value` fills in the current text. The checkbox needs the `checked` attribute only when the current value is true. HTML treats the presence of `checked` as checked, even if we write `checked="false"`, so we use an EJS conditional to include or omit it.

No new CSS is needed because our edit form uses the same elements as our new form.

🎓 **You Do:** Open Edit for a ready fruit and a fruit that is not ready. Confirm that the inputs match their existing data. Predict which request the Save Changes button will send. Submitting is expected to fail until we add the Update route.
