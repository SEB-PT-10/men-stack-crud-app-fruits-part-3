<h1>
  <span class="headline">Fruits - Part 3</span>
  <span class="subhead">Concepts</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to distinguish displaying an edit form from updating or deleting a document.

## Change information we already saved

A fruit shop can already add fruits and view them. Next, staff need to correct a fruit's details and remove a fruit from the list.

These features complete **CRUD**:

| Operation | Part 3 action |
| --- | --- |
| Update | Change an existing fruit's name, image or readiness |
| Delete | Remove an existing fruit document |

An update keeps the existing document's `_id`. A delete removes that document.

## Displaying a form and saving its data are separate jobs

We used this pattern when creating a fruit. We will repeat it when editing:

| Job | Creating a fruit | Editing a fruit |
| --- | --- | --- |
| Display a form | `GET /fruits/new` | `GET /fruits/:fruitId/edit` |
| Save submitted values | `POST /fruits` | `PUT /fruits/:fruitId` |

For an edit, `req.params.fruitId` identifies the document. `req.body` contains the new values. We will also add `DELETE /fruits/:fruitId` to remove a document.

Our forms send GET or POST requests. In the next section, we will add middleware that lets Express treat a form's POST request as DELETE or PUT.

🎓 **You Do:** Write the route from the table for each action: open the edit form, then save a changed name. Identify which request needs the fruit ID and new form values.
