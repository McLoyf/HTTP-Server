<body>
    <h1>HTTP Server</h1>

<p>
    A simple Node.js HTTP server that serves static pages, CSS, images, and basic API routes without Express.
</p>

<h2>Features</h2>
<ul>
    <li>Serves HTML pages from the <code>public</code> folder</li>
    <li>Serves CSS and image files</li>
    <li>Includes a sample JSON API route</li>
    <li>Accepts contact form data with <code>POST /api/contact</code></li>
    </ul>

<h2>Project Structure</h2>
    <pre>
HTTP-Server/
├── server.js
├── public/
│   ├── index.html
│   ├── about.html
│   ├── projects.html
│   ├── contact.html
│   ├── style.css
│   └── images/
│       └── profile.png
└── package.json
    </pre>

<h2>Run</h2>
<pre>
npm install
node server.js
</pre>

<p>Open in the browser:</p>
<pre>
http://localhost:3000
</pre>

<h2>Routes</h2>
<pre>
GET  /              Home page
GET  /about         About page
GET  /projects      Projects page
GET  /contact       Contact page
GET  /style.css     CSS file
GET  /images/...    Image files
GET  /api/data      Sample JSON data
POST /api/contact   Accepts contact form data
</pre>

<h2>Contact API Test</h2>
    <p>Use Postman:</p>
    <pre>
POST http://localhost:3000/api/contact

Content-Type: application.json

{
    "name": John Doe,
    "email": "email",
    "message": "Really cool message"
}
    </pre>

<h2>Image Example</h2>
<pre>
http://localhost:3000/images/profile.png
</pre>