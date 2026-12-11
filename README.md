# Parkspot-ADBMS-LAB
ParkSpot: a parking slot reservation web app built with Node.js, Express and MongoDB. Demonstrates schema validation, indexes, query optimization, aggregation, transactions, concurrency control, role-based access and large-data handling, plus an AI-powered natural language search.
## Technologies Used

- Node.js

- Express.js

- MongoDB

- HTML, CSS, JavaScript

- Gmail SMTP for email notifications

## Installation

1. Install Node.js and MongoDB.

2. Clone this repository.

3. Install dependencies:

```bash

npm install

```

4. Configure MongoDB and email credentials.

5. Initialize the database:

```bash

node initiate.js

node setup.js

node seed.js

```

6. Start the application:

```bash

node server.js

```

7. Open your browser at:

http://localhost:3000

## Project Purpose

This project demonstrates practical implementation of database management concepts, backend development, data integrity, security, and blood inventory management.

##App features

Browse and filter parking lots by area, maximum rate and free slots.
A visual bay bar shows how full each lot is.
Reserve a slot with a plate number and hours, check out, or cancel for a refund.
A wallet balance for each user, and a "My reservations" history.
Admin can add lots, view reports and see all reservations in a paginated table.
One-click demo buttons for validation, explain, rollback and the last-slot race.

Bonus: AI search

Type a sentence like "cheap parking in Gulberg with free spaces" and it becomes a MongoDB filter, using Claude if an API key is set, or a built-in parser otherwise.
The server whitelists the AI's output and builds the query itself, so the AI never writes raw queries.

##Mentor:https://www.linkedin.com/in/muhammad-moiz-rashad-swe/
