<h1>
  <span class="headline">Fruits - Part 3</span>
  <span class="subhead">Build the Edit Fruit Page</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to render a form with the existing values from a single document.

## We want to correct a fruit without deleting and recreating it

## 🎓 You Do: Build the Edit Form

Let users open a form containing a fruit’s current information.

### 1. Add the Edit link

![edit-link](./assets/edit-link.png)

In `views/fruits/show.ejs`, before the Delete form:

- Add an **Edit Fruit** link.
- Link to `/fruits/FRUIT_ID_GOES_HERE/edit`, using the current fruit’s `_id`. (Look at the action in the Delete form for help with the current fruits `FRUIT_ID_GOES_HERE`)

### 2. Build the Edit form

Create `views/fruits/edit.ejs` and copy `new.ejs` into it.

- Change the title, heading, and submit button to **Edit Fruit**.
- Keep the existing labels, input IDs, and stylesheet link. **No new CSS is needed.**

### 3. Create the Edit route

![edit-form](./assets/edit-form.png)

Add a GET route for `/fruits/:fruitId/edit`:

- Render `fruits/edit.ejs`


### 4. Find the Fruit in the database and pass it to the edit form

- Use `Fruit.findById()` to find the fruit identified in the URL.
- Use `async` and `await`. Store the result in the variable `foundFruit`.
- Use the locals object to pass `foundFruit` as `fruit`.

### 5. Modify our Edit form to pre-populate with the fruit details

![edit-form-pre-populated](./assets/edit-form-pre-populated.png)

- Keep `method="POST"`.
- Set the form’s action to a new route that doesn't exist yet `/fruits/<%= fruit._id %>?_method=PUT` (we will build this route in the next section).
- Add a `value` attribute to each input.
- **Use each text input’s `value` attribute to display the fruit’s current name and image URL.**
- Use an EJS conditional to add `checked` to the checkbox when `fruit.isReadyToEat` is true (we haven't done this in class yet, so try your best or check the solution).
  
> 💡 A checkbox is checked whenever the `checked` attribute is present. Use a conditional to include or leave out the attribute.

### Test your work

- Open a fruit’s Show page.
- Click **Edit Fruit**.
- Confirm that the form contains that fruit’s name and image URL.
- Test fruits with different readiness values. Confirm that the checkbox matches each fruit.

We will handle the submission in the next step.

<details>
<summary><strong>💡 View solution</strong></summary>

<hr>

<p><strong>In views/fruits/show.ejs, before the Delete form:</strong></p>

<pre><code class="language-html">&lt;a href="/fruits/&lt;%= fruit._id %&gt;/edit"&gt;Edit Fruit&lt;/a&gt;</code></pre>

<p><strong>In server.js:</strong></p>

<pre><code class="language-javascript">app.get('/fruits/:fruitId/edit', async (req, res) =&gt; {
  const foundFruit = await Fruit.findById(req.params.fruitId)
  res.render('fruits/edit.ejs', { fruit: foundFruit })
})</code></pre>

<p><strong>In views/fruits/edit.ejs:</strong></p>

<pre><code class="language-html">&lt;!DOCTYPE html&gt;
&lt;html lang="en"&gt;
&lt;head&gt;
  &lt;meta charset="UTF-8"&gt;
  &lt;meta name="viewport" content="width=device-width, initial-scale=1.0"&gt;
  &lt;title&gt;Edit Fruit&lt;/title&gt;
  &lt;link rel="stylesheet" href="/style.css"&gt;
&lt;/head&gt;
&lt;body&gt;
  &lt;%- include('../partials/nav.ejs') %&gt;
  &lt;h1&gt;Edit Fruit&lt;/h1&gt;

  &lt;form action="/fruits/&lt;%= fruit._id %&gt;?_method=PUT" method="POST"&gt;
    &lt;label for="name"&gt;Fruit name:&lt;/label&gt;
    &lt;input type="text" id="name" name="name" value="&lt;%= fruit.name %&gt;" required&gt;

    &lt;label for="image"&gt;Image URL:&lt;/label&gt;
    &lt;input type="url" id="image" name="image" value="&lt;%= fruit.image %&gt;" required&gt;

    &lt;div&gt;
      &lt;input type="checkbox" id="is-ready" name="isReadyToEat" &lt;% if (fruit.isReadyToEat) { %&gt;checked&lt;% } %&gt;&gt;
      &lt;label for="is-ready"&gt;Ready to eat?&lt;/label&gt;
    &lt;/div&gt;

    &lt;button type="submit"&gt;Save Changes&lt;/button&gt;
  &lt;/form&gt;
&lt;/body&gt;
&lt;/html&gt;</code></pre>

<hr>

</details>

No new CSS is needed because our edit form uses the same elements as our new form.
