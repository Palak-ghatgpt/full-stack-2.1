<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Express Middleware: Logging & Bearer Token Auth</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 20px;
      line-height: 1.6;
    }
    h1, h2 {
      color: #333;
    }
    pre.code {
      background-color: #f4f4f4;
      border: 1px solid #ccc;
      padding: 10px;
      overflow-x: auto;
    }
    code {
      font-family: Consolas, monospace;
      background-color: #eef;
      padding: 2px 4px;
      border-radius: 4px;
    }
  </style>
</head>
<body>
  <h1>Middleware Implementation: Logging & Bearer Token Authentication</h1>
  <p><strong>Objective:</strong> Build two custom middleware in Express — one for logging request details, and another for verifying a fixed Bearer token (`mysecrettoken`) to protect specific routes.</p>

  <h2>1. Setup & Dependencies</h2>
  <pre class="code"><code>
// In your project folder
npm init -y
npm install express
  </code></pre>

  <h2>2. server.js (Main file)</h2>
  <pre class="code"><code>
const express = require('express');
const app = express();
const PORT = process.env.PORT || 3000;

// Fixed token for demo
const VALID_TOKEN = 'mysecrettoken';

// Middleware #1: Logging
app.use((req, res, next) => {
  const now = new Date().toISOString();
  console.log(\`[\${now}] \${req.method} \${req.originalUrl}\`);
  next();
});

// Middleware #2: Bearer token authentication for protected routes
function bearerAuth(req, res, next) {
  const authHeader = req.headers['authorization'];
  if (!authHeader) {
    return res.status(401).json({ message: 'Authorization header missing' });
  }
  const parts = authHeader.split(' ');
  if (parts.length !== 2 || parts[0] !== 'Bearer') {
    return res.status(401).json({ message: 'Invalid Authorization header format' });
  }
  const token = parts[1];
  if (token !== VALID_TOKEN) {
    return res.status(403).json({ message: 'Invalid token, access denied' });
  }
  // Token is valid
  next();
}

// Public route (no auth)
app.get('/public', (req, res) => {
  res.json({ message: 'This is a public route — no token required.' });
});

// Protected route (requires correct Bearer token)
app.get('/protected', bearerAuth, (req, res) => {
  res.json({ message: 'Access granted to protected route!' });
});

// Start server
app.listen(PORT, () => {
  console.log(\`Server running on port \${PORT}\`);
});
  </code></pre>

  <h2>3. How to Test</h2>
  <ul>
    <li>Start the server: <code>node server.js</code></li>
    <li>Access the public route:  
      <code>curl http://localhost:3000/public</code> — should succeed without token.</li>
    <li>Access the protected route **without** token:  
      <code>curl http://localhost:3000/protected</code> — should get a 401 or 403.</li>
    <li>Access the protected route **with** token:  
      <code>curl -H "Authorization: Bearer mysecrettoken" http://localhost:3000/protected</code> — should succeed and return the message.</li>
    <li>Check the console logs to see each request logged via the logging middleware.</li>
  </ul>

  <h2>4. Summary</h2>
  <p>In this example you:</p>
  <ol>
    <li>Created a logging middleware that captures request method, URL and timestamp. (see Express middleware docs) :contentReference[oaicite:1]{index=1}</li>
    <li>Created a bearer token authentication middleware that checks for an `Authorization: Bearer &lt;token&gt;` header and compares against a predefined token.</li>
    <li>Applied the logging middleware globally (via <code>app.use()</code>), and applied the auth middleware specifically to the protected route.</li>
    <li>Created one public route and one protected route to demonstrate the difference.</li>
  </ol>
  <p>You can extend this by using dynamic tokens (JWT), real user authentication, role-based logic, etc.</p>

</body>
</html>
