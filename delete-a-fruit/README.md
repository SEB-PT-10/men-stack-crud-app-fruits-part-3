<h1>
  <span class="headline">Fruits - Part 3</span>
  <span class="subhead">Delete a Fruit</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to use method override to send a DELETE request and remove a document.

## We need a way to remove a fruit

The RESTful route for deleting one fruit is `DELETE /fruits/:fruitId`. Our HTML forms support GET and POST requests, but not DELETE or PUT directly. We can use a middleware package called `method-override` to tell Express to treat a POST as a DELETE or PUT.

Stop nodemon with Ctrl+C:

```bash
npm i method-override
```

Near the other imports, add:

```js
const methodOverride = require('method-override')
```

Below `app.use(express.urlencoded({ extended: false }))` and above all routes, add:

```js
app.use(methodOverride('_method'))
```

## Sending a DELETE Request from a Form

HTML forms can send GET and POST requests, but they cannot directly send a DELETE request.

We installed **method-override** to help with this. It is middleware: code that runs between receiving a request and reaching our route.

This middleware looks for a query parameter named `_method`.

For our delete form:

- Keep the form’s `method` set to `"POST"`.
- Add `?_method=DELETE` to the end of its `action` URL.

For example, the action will follow this pattern:

```text
/fruits/<%= fruit._id %>?_method=DELETE
```

When we submit the form:

1. The browser sends a **POST** request.
2. The middleware reads `_method=DELETE`.
3. It changes the request’s method inside Express to **DELETE**.
4. Express matches the request to our `app.delete()` route.

> 💡 The middleware changes how Express routes the request. We still need to write the code that deletes the fruit.

## 🎓 You Do: Delete a Fruit

Add a working **Delete Fruit** button to the Show page.

### 1. Build the form

![delete-button](./assets/delete-button.png)

In `views/fruits/show.ejs`, add a form with:

- **Action:** `/fruits/<%= fruit._id %>?_method=DELETE`
- **Method:** `POST`
- **Submit button:** Delete Fruit
- **Button class:** `delete-button`
- In `public/style.css`, give `.delete-button` a background color of `#a33131`.

> 💡 No inputs are needed. The fruit's ID is already in the URL!

### 2. Create and test the route

![delete-message](./assets/delete-route-message.png)

In `server.js`:

- Create a DELETE route using `app.delete()`.
- Use a dynamic URL (look back at the SHOW route for help).
- Display: `Delete fruit: THE_FRUIT_ID`

Click **Delete Fruit**. You should see the fruit's ID in the browser.

The fruit should still exist in the database.

### 3. Delete the fruit from the database

<details>
<summary><strong>Example Image</strong></summary>
<img src="men-stack-crud-app-fruits-part-3/delete-a-fruit/assets/deleting-a-fruit.gif">
</details>

<br>

<!-- ![delete-fruit](./assets/deleting-a-fruit.gif) -->

Update your DELETE route:

- Use `Fruit.findByIdAndDelete()` to delete the fruit by its _id (make sure to pass the _id as an argument).
- Use `async` and `await` to wait for the database operation.
- Replace `res.send()` with a redirect to `/fruits`.

**Test your work:**

- Open a fruit's Show page.
- Click **Delete Fruit**.
- Confirm that you return to the Index page.
- Confirm that only the selected fruit has been deleted.


<details>
<summary><strong>💡 View solution</strong></summary>

<hr>

<p><strong>The form in views/fruits/show.ejs:</strong></p>

<pre><code class="language-html">&lt;form action="/fruits/&lt;%= fruit._id %&gt;?_method=DELETE" method="POST"&gt;
  &lt;button class="delete-button" type="submit"&gt;Delete Fruit&lt;/button&gt;
&lt;/form&gt;</code></pre>

<p><strong>The button style in public/style.css:</strong></p>

<pre><code class="language-css">.delete-button {
  background: #a33131;
}</code></pre>

<p><strong>The temporary route for testing:</strong></p>

<pre><code class="language-javascript">app.delete('/fruits/:fruitId', (req, res) =&gt; {
  res.send('Delete fruit: ' + req.params.fruitId)
})</code></pre>

<p><strong>After testing, replace it with the completed route:</strong></p>

<pre><code class="language-javascript">app.delete('/fruits/:fruitId', async (req, res) =&gt; {
  await Fruit.findByIdAndDelete(req.params.fruitId)
  res.redirect('/fruits')
})</code></pre>

<p><code>req.params.fruitId</code> identifies the document to delete. We wait for deletion to finish before redirecting the browser to the updated list.</p>

<hr>

</details>