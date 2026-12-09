<h1>
  <span class="headline">Fruits - Part 3</span>
  <span class="subhead">Update a Fruit</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to use a PUT route to save changes to an existing document.

## Problem: Our edit form can send data, but nothing saves it yet

Add a temporary Update route to check the request before touching the database:

```js
app.put('/fruits/:fruitId', (req, res) => {
  console.log(req.params.fruitId);
  console.log(req.body);
  res.send(req.body);
});
```

Submit the Edit form. The URL parameter identifies which fruit to update, and the body contains the new values. We need both.

Replace the route:

```js
app.put('/fruits/:fruitId', async (req, res) => {
  if (req.body.isReadyToEat === 'on') {
    req.body.isReadyToEat = true;
  } else {
    req.body.isReadyToEat = false;
  }

  await Fruit.findByIdAndUpdate(req.params.fruitId, req.body);
  res.redirect(`/fruits/${req.params.fruitId}`);
});
```

We repeat the checkbox conversion from Create. `Fruit.findByIdAndUpdate()` receives the ID first and the new data second. Instead of creating a new document, it changes the existing one. We redirect to the fruit's Show page so the user sees the changes.

🎓 **You Do:** Change a fruit's name, image and readiness. Check the Show page and Compass. Did the `_id` change? Did the number of documents change? Try unchecking a previously checked fruit.

You have now built all four CRUD operations using seven RESTful resource routes!
