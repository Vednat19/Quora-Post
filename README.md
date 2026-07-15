# Quora Post

A simple Quora-inspired CRUD application built with **Node.js**, **Express.js**, and **EJS**. This project demonstrates the implementation of RESTful routes, server-side rendering, and basic CRUD (Create, Read, Update, Delete) operations.

## Features

- Create a new post
- View all posts
- View a single post
- Edit an existing post
- Update post content using PATCH requests
- RESTful routing
- Server-side rendering with EJS
- UUID-based unique post IDs
- Method Override for supporting PATCH requests through HTML forms

## Tech Stack

- Node.js
- Express.js
- EJS
- HTML5
- CSS3
- UUID
- Method Override

## Project Structure

```
Quora-Post/
│
├── public/
│   └── style.css
│
├── views/
│   ├── index.ejs
│   ├── new.ejs
│   ├── show.ejs
│   └── edit.ejs
│
├── index.js
├── package.json
└── README.md
```

## Installation

1. Clone the repository

```bash
git clone https://github.com/your-username/quora-post.git
```

2. Navigate to the project directory

```bash
cd quora-post
```

3. Install dependencies

```bash
npm install
```

4. Start the server

```bash
node index.js
```

or, if you have Nodemon installed:

```bash
nodemon index.js
```

5. Open your browser

```
http://localhost:3000/posts
```

## RESTful Routes

| Method | Route | Description |
|---------|-------|-------------|
| GET | `/posts` | Display all posts |
| GET | `/posts/new` | Show form to create a new post |
| POST | `/posts` | Create a new post |
| GET | `/posts/:id` | Display a specific post |
| GET | `/posts/:id/edit` | Show edit form |
| PATCH | `/posts/:id` | Update a post |

## Packages Used

```bash
express
ejs
uuid
method-override
```

## Learning Outcomes

This project helped in understanding:

- Express.js fundamentals
- RESTful API design
- CRUD operations
- EJS templating
- Express middleware
- Method Override
- UUID generation
- Route parameters
- Form handling
- Static files in Express

## Future Improvements

- Delete post functionality
- MongoDB integration
- User authentication
- Responsive UI
- Rich text editor
- Search posts
- Like and comment system
- User profiles

## Author

**Vedant**
