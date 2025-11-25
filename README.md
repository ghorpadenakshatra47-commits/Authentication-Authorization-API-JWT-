# JWT Auth API (05-node-auth-api)

This project is a simple Node.js and Express API for user authentication using JSON Web Tokens (JWT). It demonstrates user registration, login, and protected routes.

## Folder Structure

```
05-node-auth-api/
├── config/
│   └── db.js
├── controllers/
│   └── authController.js
├── middleware/
│   └── authMiddleware.js
├── models/
│   └── User.js
├── routes/
│   └── authRoutes.js
└── server.js
└── package.json
└── README.md
```

## Steps to Run the Project

1.  **Clone the repository:**
    ```bash
    git clone <your-repo-url>
    cd 05-node-auth-api
    ```

2.  **Install dependencies:**
    ```bash
    npm install
    ```

3.  **Set up your MongoDB:**
    *   Make sure you have MongoDB installed and running.
    *   The connection string in `config/db.js` is set to `mongodb://localhost:27017/node-auth`. You can change this if your setup is different.

4.  **Run the application:**
    ```bash
    npm start
    ```
    The API will be running on `http://localhost:5000`.

## How to Explain the Project in an Interview

"This project is a Node.js and Express API that implements user authentication using JWT. It includes routes for user registration, login, and a protected route that requires a valid token. This project demonstrates my understanding of backend development, RESTful API design, database integration (MongoDB), password hashing with bcrypt, and secure authentication flows using JWTs. It highlights my ability to build robust and secure server-side applications."

## Resume Description

*   Developed a JWT-based authentication API using Node.js and Express, enabling secure user registration and login.
*   Implemented protected routes and utilized bcrypt for password hashing and MongoDB for user data storage.
*   Demonstrated expertise in building secure and scalable backend services.

## GitHub Upload Instructions

1.  **Initialize a Git repository in your project folder:**
    ```bash
    git init
    ```

2.  **Add all the files to the staging area:**
    ```bash
    git add .
    ```

3.  **Commit the files:**
    ```bash
    git commit -m "Initial commit: Node JWT Auth API"
    ```

4.  **Create a new repository on GitHub.**

5.  **Link your local repository to the remote one on GitHub:**
    ```bash
    git remote add origin <your-new-github-repo-url>
    ```

6.  **Push your code to GitHub:**
    ```bash
    git push -u origin master
    ```
