# Technical Manual - SocialApp

## System Architecture
SocialApp is a Server-Side Rendered (SSR) web application that follows a monolithic architecture with a lightweight client.

*   **Backend**: Python 3.12+ using the FastAPI framework.
*   **Database**: MongoDB (NoSQL).
*   **Frontend**: HTML5, CSS3, and Vanilla JavaScript. Views are processed using the Jinja2 template engine.
*   **Infrastructure**: Container-oriented deployment using Docker Compose, served through an Nginx reverse proxy with SSL certificates (`cert-public.pem`).

---

## Dependencies and Libraries (Backend)

The core of the backend is located in `app/main.py`. Below are the main libraries detailed:

### 1. FastAPI (`fastapi`)
Main web framework and router. It handles HTTP requests, endpoint dispatching, and dependency injection. It is used for its high asynchronous performance and simplicity in defining routes (`@app.get`, `@app.post`).

### 2. Motor (`motor.motor_asyncio`)
Official asynchronous MongoDB driver for Python. It allows non-blocking I/O operations on the database, which is vital in FastAPI applications. It is used for collections like `users_collection` and `posts_collection` via `await` calls.

### 3. Uvicorn (`uvicorn`)
The ASGI (Asynchronous Server Gateway Interface) web server used to run the FastAPI application and act as a bridge to Nginx.

### 4. Jinja2 (`fastapi.templating.Jinja2Templates`)
The Python template engine. It allows the dynamic injection of backend data (such as user session variables and posts) directly into the `.html` files in the `templates/` folder before serving them to the client.

### 5. Passlib (`passlib.hash.pbkdf2_sha256`)
Security hashing library. All passwords are encrypted before being stored in MongoDB. It uses the `pbkdf2_sha256` algorithm to ensure there is no plain text in the database, which is vital against security breaches.

### 6. Starlette Middleware (`starlette.middleware.sessions`)
In charge of secure session persistence. It generates encrypted cookies (thanks to a `secret_key`) to maintain the user's login state while navigating between different pages of the social network.

### 7. HTTPX (`httpx`)
Asynchronous HTTP client used on the server. In the `/navbar-info` route, it allows making concurrent calls to external APIs (GeoJS for IP-location and Open-Meteo for weather data) without freezing the main thread of the FastAPI server.

### 8. Standard Python Utilities
*   **`os` and `shutil`**: File system management, creation of static paths (`static/uploads/`), and secure saving on disk of binary uploads of profile pictures and videos.
*   **`datetime`**: Generation of universal timestamps for posts, and prefixes to avoid file name collisions (`YYMMDDHHMMSS-name.jpg`).
*   **`bson.ObjectId`**: Conversion and handling of MongoDB's unique 24-character hexadecimal IDs.

---

## Internal Client Logic (Frontend)

The `static/app.js` file handles reactivity in the user's browser using modern Vanilla JS.

### Event Delegation
Instead of assigning static events (`onclick`) to individual buttons that may appear or disappear (due to asynchronous loading), SocialApp uses **Event Delegation**.
A single `EventListener` is attached to the `document` or the main container (`posts-container`). This listener intercepts clicks (`e.target`) and identifies if they correspond to a "Like", "Delete Comment", or "Follow" button, triggering the corresponding behavior.

### Asynchronous Fetch Requests (AJAX)
Critical actions such as "Likes", "Follows", deleting comments, and obtaining the weather (`updateNavbarInfo`) are performed silently in the background using `fetch()`. This allows updating parts of the DOM dynamically without the user suffering annoying page reloads, offering a feel similar to an SPA (Single Page Application).
