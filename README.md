# Stayfinder

Stayfinder is a complete full-stack web application built with Node.js, Express, and MongoDB. It allows users to browse, create, edit, and delete property listings and accommodations.

## Features (Phase 1)

Currently, the project is in **Phase 1**, which includes full CRUD operations for essential listing functionalities:

- **Browse Listings:** View all available properties and accommodations.
- **Detailed View:** See specific information for each listing including title, description, price, location, and country.
- **Add New Listings:** Users can add their own property listings to the platform.
- **Edit & Update:** Existing listings can be updated with new information.
- **Delete Listings:** Properties can be removed from the platform.
- **RESTful Architecture:** Follows standard REST API conventions for routing.

### Upcoming Features (Phase 2)
Further enhancements, user authentication, reviews, and advanced functionalities will be developed and released in **Phase 2** of the project.

## Tech Stack

- **Backend:** Node.js, Express.js
- **Database:** MongoDB, Mongoose (ODM)
- **Frontend Template Engine:** EJS (Embedded JavaScript templating)
- **Other Dependencies:** `method-override` (for PUT/DELETE requests)

## Prerequisites

Before running the project, make sure you have the following installed on your system:
- [Node.js](https://nodejs.org/)
- [MongoDB](https://www.mongodb.com/try/download/community) (Running locally on default port 27017)

## Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/AdarshBhoutekar/stayfinder.git
   cd stayfinder
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Install Nodemon (Optional but Recommended)**
   Nodemon is used to automatically restart the server when file changes in the directory are detected.
   ```bash
   npm install -g nodemon
   ```

4. **Start MongoDB Server**
   Ensure your local MongoDB server is running.

5. **Initialize Database with Sample Data (Optional)**
   If you want to populate the database with some initial sample data:
   ```bash
   node init/index.js
   ```

6. **Run the Application using Nodemon**
   Using `nodemon` will automatically restart the server whenever you save a file:
   ```bash
   npx nodemon app.js
   ```
   *(Alternatively, if you have it installed globally, simply run `nodemon app.js`)*

7. **View the App**
   Open your browser and navigate to: [http://localhost:8080/listings](http://localhost:8080/listings)

## Project Structure

- `app.js`: Main application entry point and route definitions.
- `models/listing.js`: Mongoose schema and model for property listings.
- `views/`: EJS templates for rendering the user interface (`index`, `show`, `new`, `edit`).
- `init/`: Scripts to initialize the database with sample data.

## API Endpoints

| HTTP Method | Route | Description |
| :--- | :--- | :--- |
| **GET** | `/listings` | Show all listings |
| **GET** | `/listings/new` | Show form to create new listing |
| **POST** | `/listings` | Create a new listing |
| **GET** | `/listings/:id` | Show a specific listing |
| **GET** | `/listings/:id/edit` | Show form to edit a listing |
| **PUT** | `/listings/:id` | Update a specific listing |
| **DELETE** | `/listings/:id` | Delete a specific listing |

---

