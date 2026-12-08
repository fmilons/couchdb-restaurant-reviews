# CouchDB Restaurant Reviews

A web app for listing restaurants and attaching reviews, backed by Apache CouchDB.

Built for CSC 561B NoSQL Databases at the University of Illinois Springfield, Fall 2026.

## Tech
Node.js, Express, EJS, CouchDB (`node-couchdb`), multer, express-validator

## What I built
The starter server could only list restaurants from a CouchDB view. I added the rest of the CRUD in [`server.js`](server.js):

- **Add a restaurant** (`POST /restaurant/add`), with server-side validation that name and website are filled in.
- **Edit form** (`GET /restaurant/edit/:id`) that loads the document from CouchDB.
- **Update** (`PUT /restaurant/update/:id`), including a review file upload held in memory with a 5 MB limit.
- **Delete** (`DELETE /restaurant/delete/:id`).
- The edit view and the error display on the index page.

## What was provided
Dr. Tulio Llosa provided the starter `server.js`: Express setup, logging, the CouchDB connection, and the route that lists restaurants. His original is kept unchanged in [`starter/server-original.js`](starter/server-original.js), so you can compare it with my `server.js`.

## Run it
1. Start CouchDB and create a `restaurants` database with a view listing all documents.
2. `npm install`
3. Set the CouchDB host and view names at the top of `server.js`.
4. `npm start`
