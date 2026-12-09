<h1>
  <span class="headline">Fruits - Part 3</span>
  <span class="subhead">Update a Fruit</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to use a PUT route to save changes to an existing document.

## 🎓 You Do: Save Changes to a Fruit

Our Edit form sends updated information. Complete the Update route to save it.

### 1. Check the submitted data

![res.send](./assets/res-send.png)

![terminal](./assets/terminal.png)

Create a PUT route for `/fruits/:fruitId`:

- Send a message to the client/browser with the fruit’s ID from the URL.
- Log the submitted form data.

**Test your work:**

- Open a fruit’s Edit page.
- Change its name and click **Save Changes**.
- Check the ID and submitted data in the terminal.

> 💡 The URL identifies **which fruit** to update. The form data contains **the new values**. We need both.

### 2. Update the document

<details>
<summary><strong>Example Image</strong></summary>
<img src="assets/edit-redirect.gif">
</details>

<br>

`Fruit.findByIdAndUpdate()` accepts two arguments: the fruit’s ID first, then the new data.

Update your PUT route:

- Repeat the checkbox conversion from the Create route.
- Use `Fruit.findByIdAndUpdate()` with the ID as the first argument and the submitted form data as the second argument.
- Use `async` and `await` to wait for the database operation.
- Replace `res.send()` with a redirect to that fruit’s **Show page**.

**Test your work:**

- Edit a fruit’s name and image URL, then save.
- Confirm that its Show page displays the changes.
- Test the checkbox once checked and once unchecked.
- Confirm that the fruit keeps the same ID and no extra fruit is created.

<details>
<summary><strong>💡 View solution</strong></summary>

<hr>

<p><strong>The temporary route for testing:</strong></p>

<pre><code class="language-javascript">app.put('/fruits/:fruitId', (req, res) =&gt; {
  console.log(req.body)
  res.send(`Edited fruit: ${req.params.fruitId}`)
})</code></pre>

<p><strong>After testing, replace it with the completed route:</strong></p>

<pre><code class="language-javascript">app.put('/fruits/:fruitId', async (req, res) =&gt; {
  if (req.body.isReadyToEat === 'on') {
    req.body.isReadyToEat = true
  } else {
    req.body.isReadyToEat = false
  }

  await Fruit.findByIdAndUpdate(req.params.fruitId, req.body)
  res.redirect(`/fruits/${req.params.fruitId}`)
})</code></pre>

<p><code>req.params.fruitId</code> identifies the document. <code>req.body</code> provides its updated values. After saving, we redirect to that fruit’s Show page.</p>

<hr>

</details>

<br>

🎉 You have now built all four CRUD operations using seven RESTful resource routes!
