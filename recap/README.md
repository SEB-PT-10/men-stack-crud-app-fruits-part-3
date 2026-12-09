<h1>
  <span class="headline">Fruits - Part 3</span>
  <span class="subhead">Recap and Practice</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to connect the routes, forms, models and database operations.

## Routes in the order we learned them

| Route | Method | URL | Database operation |
| --- | --- | --- | --- |
| Home | GET | `/` | None |
| New | GET | `/fruits/new` | None |
| Create | POST | `/fruits` | `Fruit.create(req.body)` |
| Index | GET | `/fruits` | `Fruit.find({})` |
| Show | GET | `/fruits/:fruitId` | `Fruit.findById(req.params.fruitId)` |
| Delete | DELETE | `/fruits/:fruitId` | `Fruit.findByIdAndDelete(req.params.fruitId)` |
| Edit | GET | `/fruits/:fruitId/edit` | `Fruit.findById(req.params.fruitId)` |
| Update | PUT | `/fruits/:fruitId` | `Fruit.findByIdAndUpdate(req.params.fruitId, req.body)` |

The seven resource routes plus Home give us eight routes in total. Create and Index first used the array, then we changed their storage code to use MongoDB.

| Express property | What we use it for |
| --- | --- |
| `req.params` | The ID in a route such as `/fruits/:fruitId` |
| `req.body` | Values submitted from a form |
| `req.query` | Extra URL information, such as filters; `_method` is read by our middleware |
| `res.render()` | Render an EJS page |
| `res.redirect()` | Ask the browser to navigate to another route |

## The full request cycle

1. Browser submits the form (`POST /fruits`)
2. Express parses the form and calls our Create route
3. Our route prepares the object and awaits Fruit.create()
4. Mongoose sends the data to MongoDB
5. MongoDB saves the document
6. Express redirects to /fruits
7. Browser sends GET /fruits
8. Express awaits Fruit.find({}), then renders index.ejs
9. Browser displays the updated page


> 💡 This is a learning application, not a production-ready service. Browser validation can be bypassed. Later lessons should cover server-side validation, database errors, missing IDs, authorization and safe handling of user-provided URLs before deploying a public app.


## Optional Level Ups

Choose a challenge below. Complete **7 before 8**.

### 1. Add a Description and Amount

- Add `description` as a `String` and `amount` as a `Number` to the Fruit schema.
- Add a `<textarea>` for the description to both forms.
- Add a number input for the amount, allowing whole numbers of zero or more.
- Fill both fields with their current values in the Edit form.
- Display both values on the Show page.
- Include the new controls in our existing form styling.

**Test your work:** Create a fruit with a description and amount, then edit both. Confirm that the Show page displays the changes.

<details>
<summary><strong>💡 View solution</strong></summary>

<p>Add these properties to your existing Fruit schema. Remember the comma between properties:</p>

<pre><code class="language-javascript">description: String,
amount: Number</code></pre>

<p><strong>Inside the New form:</strong></p>

<pre><code class="language-html">&lt;label for="description"&gt;Description:&lt;/label&gt;
&lt;textarea id="description" name="description" rows="4"&gt;&lt;/textarea&gt;

&lt;label for="amount"&gt;Amount:&lt;/label&gt;
&lt;input type="number" id="amount" name="amount" min="0" step="1" required&gt;</code></pre>

<p><strong>Inside the Edit form:</strong></p>

<pre><code class="language-html">&lt;label for="description"&gt;Description:&lt;/label&gt;
&lt;textarea id="description" name="description" rows="4"&gt;&lt;%= fruit.description %&gt;&lt;/textarea&gt;

&lt;label for="amount"&gt;Amount:&lt;/label&gt;
&lt;input type="number" id="amount" name="amount" min="0" step="1" value="&lt;%= fruit.amount %&gt;" required&gt;</code></pre>

<p>A textarea’s starting text goes <strong>between its opening and closing tags</strong>. It does not use a <code>value</code> attribute.</p>

<p><strong>On the Show page:</strong></p>

<pre><code class="language-html">&lt;p&gt;Description: &lt;%= fruit.description %&gt;&lt;/p&gt;
&lt;p&gt;Amount: &lt;%= fruit.amount %&gt;&lt;/p&gt;</code></pre>

<p><strong>In public/style.css:</strong></p>

<p>Find the rule that styles our text inputs, URL inputs, and buttons. Replace its selector—the part before the opening brace—with:</p>

<pre><code class="language-css">input[type="text"], input[type="url"], input[type="number"], textarea, button</code></pre>

<p>Keep the declarations inside the rule unchanged. This applies the same styling to our new controls.</p>

<p>Save your JavaScript changes so nodemon restarts. Edit and save existing fruits to populate their new fields.</p>

<p>If you complete challenge 5, include both <code>description</code> and <code>amount</code> in your new data object.</p>

</details>

### 2. Filter Ready-to-Eat Fruits

Update the existing Index route:

- When the URL contains `?ready=yes`, display only ready-to-eat fruits.
- Otherwise, display all fruits.
- Keep GET requests for reading data.

**Test your work:** Compare `/fruits` with `/fruits?ready=yes`. Include both ready and unready fruits in your database.

<details>
<summary><strong>💡 View solution</strong></summary>

<pre><code class="language-javascript">app.get('/fruits', async (req, res) =&gt; {
  let foundFruits

  if (req.query.ready === 'yes') {
    foundFruits = await Fruit.find({ isReadyToEat: true })
  } else {
    foundFruits = await Fruit.find({})
  }

  res.render('fruits/index.ejs', { fruits: foundFruits })
})</code></pre>

<p>The route stays <code>/fruits</code>. We read the query parameter inside its callback.</p>

</details>

### 3. Count the Fruits

- Add a message to the Index page showing how many fruits are displayed.
- Use the array already passed to the view.

**Test your work:** Add or delete a fruit and check the count. If you completed the filter, confirm that the count matches the filtered list.

<details>
<summary><strong>💡 View solution</strong></summary>

<p>In <code>views/fruits/index.ejs</code>, below the heading:</p>

<pre><code class="language-html">&lt;p&gt;Fruits shown: &lt;%= fruits.length %&gt;&lt;/p&gt;</code></pre>

</details>

### 4. Create CSS Variables

In `public/style.css`:

- Define color variables inside `:root`.
- Use names such as `--primary`, `--secondary`, `--danger`, `--light`, and `--dark`.
- Replace matching color values with `var()`.

**Test your work:** Change `--primary` once. Confirm that every element using it changes color.

<details>
<summary><strong>💡 View solution</strong></summary>

<p>Add these variables at the top of your stylesheet:</p>

<pre><code class="language-css">:root {
  --primary: #28613d;
  --secondary: #cad8c6;
  --danger: #a33131;
  --light: #ffffff;
  --dark: #243324;
}</code></pre>

<p>Update the matching declarations in your existing rules. Keep their other declarations, such as padding, spacing, and border radius:</p>

<pre><code class="language-css">body {
  color: var(--dark);
}

input[type="text"], input[type="url"], button {
  border: 1px solid var(--secondary);
}

button {
  background: var(--primary);
  color: var(--light);
}

.delete-button {
  background: var(--danger);
}

.fruit-card {
  background: var(--light);
}</code></pre>

<p>Continue replacing these colors wherever they appear elsewhere in your stylesheet.</p>

</details>

### 5. Choose Which Form Data to Save

Update both the Create and Update routes:

- Build a new object named `fruitData`.
- Copy only `name`, `image`, and `isReadyToEat` from the submitted data.
- Convert the checkbox value into a Boolean.
- Pass `fruitData` to Mongoose.
- Include `description` if you added that field.

**Test your work:** Log `fruitData` and inspect its properties. Test creating and editing fruits with the checkbox checked and unchecked.

<details>
<summary><strong>💡 View solution</strong></summary>

<p>In both routes, replace the existing checkbox conversion with this block:</p>

<pre><code class="language-javascript">let isReadyToEat

if (req.body.isReadyToEat === 'on') {
  isReadyToEat = true
} else {
  isReadyToEat = false
}

const fruitData = {
  name: req.body.name,
  image: req.body.image,
  isReadyToEat: isReadyToEat
}

console.log(fruitData)</code></pre>

<p>If you added descriptions, include this property inside <code>fruitData</code> too:</p>

<pre><code class="language-javascript">description: req.body.description</code></pre>

<p>Finish the Create route with:</p>

<pre><code class="language-javascript">await Fruit.create(fruitData)
res.redirect('/fruits')</code></pre>

<p>Finish the Update route with:</p>

<pre><code class="language-javascript">await Fruit.findByIdAndUpdate(req.params.fruitId, fruitData)
res.redirect(`/fruits/${req.params.fruitId}`)</code></pre>

<p>Keep both route callbacks <code>async</code>. Each route now builds an object containing only the fields we chose.</p>

</details>

### 6. Create a Footer Partial

- Create `views/partials/footer.ejs`.
- Add a `<footer>` containing a short message about the app.
- Include it on every page, before `</body>`.

**Test your work:** Change the footer message once. Confirm that the change appears on every page.

<details>
<summary><strong>💡 View solution</strong></summary>

<p>Create the file:</p>

<pre><code class="language-bash">touch views/partials/footer.ejs</code></pre>

<p>In the partial:</p>

<pre><code class="language-html">&lt;footer&gt;
  &lt;p&gt;Fruits App — Built with Express and MongoDB&lt;/p&gt;
&lt;/footer&gt;</code></pre>

<p>In pages inside <code>views/fruits</code>, before <code>&lt;/body&gt;</code>:</p>

<pre><code class="language-html">&lt;%- include('../partials/footer.ejs') %&gt;</code></pre>

<p>In <code>views/home.ejs</code>, before <code>&lt;/body&gt;</code>:</p>

<pre><code class="language-html">&lt;%- include('partials/footer.ejs') %&gt;</code></pre>

<p>The paths differ because the fruit pages are one folder deeper than the Home page.</p>

</details>

### 7. Share the HTML Boilerplate

- Create `views/partials/head.ejs`.
- Move the repeated HTML from `<!DOCTYPE html>` through `</head>` into it.
- Include the stylesheet link in this partial.
- Use **Fruits App** as a temporary page title.
- Replace that repeated HTML in every page with an include.

Keep each page’s `<body>`, content, and closing `</body>` and `</html>` tags.

**Test your work:** Visit every page. Confirm that the content and styling still appear correctly.

<details>
<summary><strong>💡 View solution</strong></summary>

<p>Create the file:</p>

<pre><code class="language-bash">touch views/partials/head.ejs</code></pre>

<p>In the partial:</p>

<pre><code class="language-html">&lt;!DOCTYPE html&gt;
&lt;html lang="en"&gt;
&lt;head&gt;
  &lt;meta charset="UTF-8"&gt;
  &lt;meta name="viewport" content="width=device-width, initial-scale=1.0"&gt;
  &lt;title&gt;Fruits App&lt;/title&gt;
  &lt;link rel="stylesheet" href="/style.css"&gt;
&lt;/head&gt;</code></pre>

<p>Pages inside <code>views/fruits</code> should now begin with:</p>

<pre><code class="language-html">&lt;%- include('../partials/head.ejs') %&gt;
&lt;body&gt;</code></pre>

<p><code>views/home.ejs</code> should begin with:</p>

<pre><code class="language-html">&lt;%- include('partials/head.ejs') %&gt;
&lt;body&gt;</code></pre>

<p>Keep the rest of each page, including its navigation, footer, and closing tags. Remove the original boilerplate so it is not included twice.</p>

</details>

### 8. Give Each Page a Dynamic Title

Complete challenge 7 first.

- Replace the fixed title in `head.ejs` with an EJS output tag.
- Add a `title` property to the locals object in every `res.render()` call.
- Keep any existing locals, such as `fruits` or `fruit`.
- Include the fruit’s name in the Show and Edit page titles.

**Test your work:** Visit Home, Index, New, Show, and Edit. Check the browser tab’s title on each page.

<details>
<summary><strong>💡 View solution</strong></summary>

<p>In <code>views/partials/head.ejs</code>, replace the title element:</p>

<pre><code class="language-html">&lt;title&gt;&lt;%= title %&gt;&lt;/title&gt;</code></pre>

<p>Update the existing render calls in <code>server.js</code>:</p>

<pre><code class="language-javascript">// Home
res.render('home.ejs', {
  title: 'Fruits App'
})

// Index
res.render('fruits/index.ejs', {
  title: 'All Fruits',
  fruits: foundFruits
})

// New
res.render('fruits/new.ejs', {
  title: 'Add a Fruit'
})

// Show
res.render('fruits/show.ejs', {
  title: foundFruit.name,
  fruit: foundFruit
})

// Edit
res.render('fruits/edit.ejs', {
  title: 'Edit ' + foundFruit.name,
  fruit: foundFruit
})</code></pre>

<p>Place each call inside its existing route. The Index example uses <code>foundFruits</code>, as in challenge 2; use your own array variable’s name if it differs.</p>

<p>The included partial can access the page’s <code>title</code> local. Your existing include statements can stay as they are.</p>

</details>