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

## 🎓 You Do: Test our application

1. Add three fruits from the photo bank.
2. Open each fruit's Show page.
3. Edit the name, image and readiness of one fruit.
4. Delete another fruit.
5. Type `rs` in the running nodemon terminal and press Enter. Refresh the browser. Confirm the remaining fruits and their changes are still there.
6. Use Compass to verify the same data. Explain which code was responsible for each operation.

## 🎓 You Do: Transfer your knowledge

Imagine a small property listing website in Bahrain. It needs a name, an image URL and an availability checkbox for each listing. On paper, write the schema, the seven resource routes and the Mongoose methods. Do not build another application yet.

## Optional Level Up

- Add a `description` String to the schema and both forms. Display it on Show. Save your JavaScript changes so nodemon restarts, then add or edit a document to populate the new field.
- Add a GET `/fruits?ready=yes` filter using `req.query.ready` and `Fruit.find({ isReadyToEat: true })`. Keep the original behavior when the query is absent. Never use GET to modify data.
- Add a small message to the Index page showing the number of fruits.

> 💡 This is a learning application, not a production-ready service. Browser validation can be bypassed. Later lessons should cover server-side validation, database errors, missing IDs, authorization and safe handling of user-provided URLs before deploying a public app.
