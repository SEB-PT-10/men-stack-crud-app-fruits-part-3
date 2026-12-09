# Instructor Guide - Part 3

## Starting point and pacing

The completed Part 2 app, a running local MongoDB server, and familiarity with Create, Index and Show routes.

Start from the completed Part 2 app. Verify Create, Index and Show before adding any new routes. Teach method override through the Delete button, then reuse it for Update. Test each temporary route before writing the database operation. Repeat the explicit checkbox conversion in Create and Update. Test a checked checkbox becoming unchecked, and confirm an edit keeps the same document ID. Use the final route chart to distinguish GET Edit from PUT Update.

The config contains about 69 minutes of content and practice. Treat this as an estimate and allow extra time for troubleshooting and breaks.

## Consistent teaching choices

Use `nodemon server.js`, matching Intro to Express. Nodemon should already be installed. JavaScript changes trigger a server restart; EJS and CSS changes usually only need a browser refresh. Use `rs` in the running nodemon terminal for deliberate restart checks.

Keep `.ejs` in every `res.render()` call. Express selects EJS from that extension, so the lesson does not configure a default view engine.

Use one student app across all three parts. Keep code explicit, retain the navbar partial students already know, and add CSS gradually. Fruit photos remain URL strings. Test the photo links before class; the photo bank includes a download fallback.

## Repository notes

This folder is the complete curriculum source for `men-stack-crud-app-fruits-part-3`. Its README, both course landing pages and both course entries in `internal-resources/data/config.json` contain this part's lesson sequence only. The metadata structure and curriculum maintenance files are retained from the supplied lesson.

The included page layout uses the existing General Assembly curriculum assets. Preserve the usual curriculum hosting setup when publishing these repos. The Markdown files can also be read directly.
