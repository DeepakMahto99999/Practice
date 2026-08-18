### Current Features

- Express server initialized
- Modular application structure
- JSON middleware configured
- Ready for API routes
- Environment-based port configuration


## 📁 Backend Structure

- `server.js` – Starts the Express server.
- `src/app.js` – Configures the Express   application and middleware.
- `.env` – Stores environment variables such as the server port, database connection string, and JWT secret securely.  


## database integration 
`I integrated MongoDB into the backend using Mongoose. I created a separate db.js module responsible for the database connection, used the MONGO_URI environment variable instead of hard-coding the connection string, and called the connection function from server.js. If the database connection fails, the application exits rather than running without its required database.`


## Make user model 

- Created User schema using Mongoose.
- Added email validation using Regex.
- Password is hashed using `bcryptjs` before saving.
- Used `select: false` to hide password from query results.
- Created `comparePassword()` method to verify user passwords.
- Used `pre("save")` middleware to hash passwords automatically.