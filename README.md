# REST-API-

1. What is REST?

ANS.REST (Representational State Transfer) is an architectural style used for designing networked applications. It relies on standard HTTP methods and a stateless, client-server communication model. REST APIs use URIs to access resources and often return data in JSON or XML format. RESTful APIs are widely used because they're simple, scalable, and easy to understand.

2. What are HTTP methods and their use?

ANS. HTTP methods are used to perform actions on resources in a REST API. The most common ones are:
GET – Fetch data from the server.
POST – Send data to the server to create a new resource.
PUT – Update an existing resource.
PATCH – Partially update a resource.
DELETE – Remove a resource.
Each method has a specific purpose and follows HTTP protocol standards.

3. How do you handle routes in Express?

ANS. In Express.js, routes define how the app responds to client requests for specific endpoints. We use methods like app.get(), app.post(), etc. to handle different types of requests. For example:
javascript
Copy
Edit
app.get('/users', (req, res) => {
  res.send('User List');
});
We can also use Express Router to organize routes better by separating them into modules.

4. What is middleware in Express?

ANS. Middleware functions are functions that have access to the request (req), response (res), and the next() middleware in the app’s request-response cycle. Middleware can perform tasks like logging, authentication, error handling, and parsing request bodies. Example:
javascript
Copy
Edit
app.use(express.json()); // middleware to parse JSON

5. How do you parse JSON in Express?

ANS. In Express, we use the built-in middleware express.json() to parse incoming JSON payloads:
javascript
Copy
Edit
app.use(express.json());
This ensures that req.body contains the parsed JSON object.

6. What status codes do you use for CRUD?

ANS.For CRUD operations, these HTTP status codes are commonly used:

201 Created – After successfully creating a resource (POST).
200 OK – For successful read, update, or delete operations.
204 No Content – When the request is successful but there’s no content to return (DELETE or PUT).
400 Bad Request – If the request is malformed.
404 Not Found – If the resource doesn’t exist.
500 Internal Server Error – For unexpected server errors.

7. How would you handle errors in Express?

ANS. To handle errors in Express, we use an error-handling middleware. This middleware has 4 parameters: err, req, res, and next. For example:
javascript
Copy
Edit
app.use((err, req, res, next) => {
  console.error(err.stack);
  res.status(500).json({ error: 'Something went wrong!' });
});
We can also use try...catch blocks in async functions and pass errors to the error middleware using next(err).

8. What is CORS?

ANS. CORS (Cross-Origin Resource Sharing) is a security feature implemented by browsers. It prevents requests to a different domain unless that domain explicitly allows it. In Express, we can handle CORS using the cors package:
javascript
Copy
Edit
const cors = require('cors');
app.use(cors());
This enables cross-origin requests, useful in cases where frontend and backend are hosted on different domains.

9. Explain request and response objects in Express.

ANS.req (request): Contains information about the HTTP request, such as parameters, headers, body, and query strings.
res (response): Used to send a response back to the client. We can use methods like res.send(), res.json(), or res.status() to respond.
Example:
javascript
Copy
Edit
app.post('/user', (req, res) => {
  const userData = req.body;
  res.status(201).json(userData);
});

10. How do you test API endpoints?
    
ANS. API endpoints can be tested using tools like:
   Postman – for sending requests and checking responses.
   curl – command-line tool for testing APIs.

Jest + Supertest – for automated testing in Node.js projects.

We check for correct status codes, response formats, and edge case handling to ensure the API works as expected.
