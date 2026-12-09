<h1>
  <span class="headline">Fruits - Part 3</span>
  <span class="subhead">Setup</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to verify the existing MongoDB app before adding editing and deleting.

## Continue the Part 2 application

Open the **student app** named `men-stack-crud-app-fruits`. Continue in the same application repository.

Check that MongoDB Community Server is running, then use your app's existing terminal or start it from your lectures folder:

```bash
cd men-stack-crud-app-fruits
code .
nodemon server.js
```

If nodemon is already running for this app, keep that process running instead of starting a second one. Wait for `Connected to MongoDB fruits 🥭` before testing database routes.

## Confirm the starting point

| Feature | Expected behavior |
| --- | --- |
| `models/fruit.js` | The model has `name: String`, `image: String` and `isReadyToEat: Boolean` |
| `POST /fruits` | Saves a fruit with `Fruit.create()` |
| `GET /fruits` | Reads the list with `Fruit.find({})` |
| `GET /fruits/:fruitId` | Reads one fruit with `Fruit.findById()` |
| Styling | Home, New, Index and Show all link to `/style.css` |
