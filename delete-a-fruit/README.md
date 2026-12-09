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

![delete-button](./assets/delete-button.png)

Add a working **Delete Fruit** button to the Show page.

### 1. Build the form

At the bottom of `views/fruits/show.ejs`, before the closing `</body>` tag:

- Add a form with a submit button with the text **Delete Fruit**.
- Build the action URL using the current fruit’s `_id` and the method override: `/fruits/<%= fruit._id %>?_method=DELETE`
- Give the button the class `delete-button`.

We do not need inputs for this form. The fruit’s ID is already in the URL.

In `public/style.css`, give `.delete-button` a background color of `#a33131`. Our existing button styles will handle the other styling.

### 2. Check that the request reaches our route

![delete-message](./assets/delete-route-message.png)

❗️ New HTTP method in our server.js - **app.delete**

In `server.js`, create a dynamic **DELETE route** using `app.delete()`.

Use the same URL pattern as our Show route.

For now, make the route **send a response** containing:

```text
Delete fruit: THE_FRUIT_ID
```

Get the ID from the request’s URL.

**Check your work:** With the app running using `nodemon server.js`, open a fruit’s Show page and click **Delete Fruit**.

The browser should display that fruit’s ID. The fruit should still exist because we have only tested the route.

### 3. Delete the document

![delete-fruit](./assets/deleting-a-fruit.gif)

❗️ Use the `Fruit.findByIdAndDelete()` method from our Fruit model to remove the fruit from the database.  Pass the method the id of the fruit you want to delete as an argument.

- Wait for the operation to finish, using our `async` and `await` pattern.
- Replace the temporary response with a redirect to `/fruits`.

**Check your work:** Delete a fruit from its Show page. You should return to the Index page, where that fruit no longer appears. The other fruits should remain.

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