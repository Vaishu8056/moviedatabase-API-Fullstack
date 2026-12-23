MovieDatabaseReview-API

A full-stack Movie Database web application built with HTML, CSS, JavaScript, Node.js, Express, and MongoDB that allows users to search movies, watch trailers, manage watchlists, and submit ratings and reviews.

Key Features

• Dynamic Movie Discovery & Search: Interactive horizontal movie card layout with real-time search functionality.
• Movie Detail Modal: Displays movie posters, overviews, embedded trailers, download links, and user controls to add titles to a Watchlist or Favorites.
• Ratings & Reviews: Users can submit a 1–10 rating and written review directly from the modal, dynamically persisting and displaying reviews from MongoDB.
• Theme Customization: Includes a built-in Dark Mode toggle.

Tech Stack

• Frontend: HTML5 (movie.html), CSS3 (movie.css), Vanilla JavaScript (movie.js)
• Backend: Node.js, Express.js (server.js, routes/movies.js)
• Database: MongoDB, Mongoose ODM (models/Movie.js, models/Review.js)
• Configuration & Middleware: dotenv, CORS

Database Architecture

The database layer is structured across models/Movie.js and models/Review.js:
• Embedded Subdocuments (models/Movie.js): Stores user ratings, review text, and automatic createdAt timestamps directly inside the Movie document (reviews: [reviewSchema]) for fast single-query reads.
• Relational References (models/Review.js): Defines a separate Review schema linked via mongoose.Schema.Types.ObjectId (ref: 'Movie') to maintain structured associations across collections.

API Endpoints

• POST /api/movie/:id/review — Validates input (rating and review), locates the movie by movieId, and appends the review to MongoDB.
• GET /api/movie/:id/reviews — Fetches all stored reviews for a specific movie.

Local Setup

1. Clone the repository and install backend dependencies:bash
npm install
Use code with caution.
2. Create a .env file in the root directory and add your MongoDB connection string:env
PORT=5000
MONGO_URI=your_mongodb_connection_string
Use code with caution.
3. Start the backend server:bash
node server.js
Use code with caution.
4. Open movie.html in your browser to launch the frontend interface.
