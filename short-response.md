# Short Response Questions

Answer each of these questions completely but concisely. Use the proper technical terminology. You may refer to the [Marcy Lab School Docs](https://marcylabschool.gitbook.io/marcy-lab-school-docs) or Google but do NOT copy and paste definitions or explanations verbatim.

You can earn up to 6 points for each response (3 points for writing quality, 3 points for technical content).

Before submitting your responses, use a spell checker / AI to ensure that you have no grammar or spelling mistakes.

## Question 1: Servers and HTTP

What is a server? Describe the HTTP request-response cycle including the key components of a request (method, endpoint, headers, body) and a response (status code, headers, body). Use an analogy to support your explanation.

**Your Answer:**
A server is a computer or program that listens for requests from clients, processes them, and sends back responses.

The HTTP request-response cycle is how clients and servers communicate to each other on the web. 

When a client sends a request, it includes an HTTP method to specify the action, an endpoint (URL) to identify the resource, headers to provide context, and an optional body for data (POST or PATCH methods).

The server then processes the request and returns an HTTP response, which contains a status code of its success or failure, headers providing context about the response, and an optional body with data. This cycle allows clients to request information or process requests, and servers to respond with the expected result.

## Question 2: Middleware

What is middleware in Express? How does it differ from a regular controller? Explain the role of `next()` and provide an example of when middleware is useful.

**Your Answer:**
Middleware in Express is a function that runs after a request is received and before the route sends a response. It can modify the request or response and run additional logic before passing the control to the next function.

Middleware differs from a regular controller, where the middleware processes the request and calls `next()`, while a controller sends the final response using `res.send()`.

The role of `next()` is to pass control to the next middleware in the chain. Without calling `next()`, the request will hang, and no response will be sent.

Middleware is useful for when you have a group of controllers, so you don't have to keep repeating the same logic. For example, one middleware can log request information, and another can handle the actual response.


## Question 3: API Key Security

Why is it dangerous to use API keys in client-side (frontend) code? Explain how a backend server solves this problem (the "proxy" pattern). Include what role environment variables (`.env`) play in this approach.

**Your Answer:**
Having an API key in client-side code is dangerous because the frontend code is publicly accessible on the browser, allowing anyone to inspect it and gain access to the API key. This can lead to clients misusing your API key, such as exceeding rate limits or causing unexpected charges on your paid API.

A backend server solves this problem by using the proxy pattern. Instead of having the frontend calling the API directly, it sends the requests to the backend. The backend then gets the API key, makes the request to the API, and returns the response to the frontend. This makes sure the API key is never exposed to the client.

The environment variables are stored in the `.env` from the backend side to help store the API keys and other sensitive data. These variables are loaded into the server using the `dotenv` and can be access with `process.env` to keep the client from direct access to the API keys and on version control.


## Question 4: Debugging a Server

A fellow student is building an Express server. They send a `PATCH` request to `/api/bookmarks/1` using Postman, but they receive a `404` status code. List at least three things you would check to debug this issue and explain why each one could be the cause of the problem.

**Your Answer:**
1. Check whether the bookmark with ID 1 actually exists. If it doesn’t, the server will respond with a 404.
2. 