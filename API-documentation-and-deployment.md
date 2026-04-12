**This chapter should be completed by Deadline 4**

---

📑  **Chapter summary**

In this chapter, the students **are going to make the API available for others to use. To that end, they are going to write documentation and deploy the API in a network infrastucture to make it available for others to sue**

### SECTION GOALS:

- Write API documentation
- Deploy an API in an infrastucture (either Docker or server)

---

✔     **Chapter evaluation (max 19 points)**

You can get a maximum of 19 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.

---

# RESTful API documentation

## API Documentation

📑  **Content that must be included in the section**

Use any of the tools presented in Exercise 3 to document the API.

For all resources you must cover:

- The possible HTTP methods exposed by this resource
- The headers in the request and responses
- The media type utilized (in the response Content-Type header). If you are utilizing your own media-type you must describe it in the section Own media type implementation.
- The format of the HTTP request body (just for PUT/POST), providing a clear example. If necessary, comment the example.
- The format of the HTTP response body, providing a clear example. If necessary, comment the example.
- The error conditions, status code and format of the error response, providing a clear example.
- _If you are using an hypermedia type you must provide the profile utilized, including:_
    - Link relations. Include methods and format of the requests if they are defined in the media type. Use as much as possible IANA defined relations.
    - Semantic descriptors. If you utilize a descriptor used in some other profile (e.g. [schema.org](http://schema.org/docs/schemas.html)) provide the link.
    - If you are extending other profiles, do not forget to link to the extended profile.

---

https://edvic.ddns.net/api/docs/

---

# Web API deployment

**NOTE: This section might have some changes along the course, please stay tunned to possible modifications. They will be discussed in Discord / Lovelace**

## Deployment architecture

### Overview

📑  **Content that must be included in the section**

You must provide an architecture diagram of the system ready for production deployment, including all the different components as well as their connections.

---

![Deploy Diagram](uploads/Deploy-Diagram.png)

---

### Tools description

📑  **Content that must be included in the section**

List all components you are using and a description of the role and functionality that this component has in the system. Explain why this component is necessary for and list alternatives.

---
#### Infrastructure & Deployment Environment
- **Docker**: 
	- We use containerization to simplify local deployment for other developers. 
	- Setting up a new environment suitable for a tool can be troublesome, docker solves this problem by wrapping the app and the environment into a container which migrates easily. We also use Docker as our built-in monitor and control system. Docker's `restart: always` policy automatically recovers crashed containers, while Docker logs centralize our traffic and security monitoring, eliminating the need for external tools like Supervisor.
	- Alternative: Virtual Machine.
- **NGINX**: 
	- NGINX is deployed as the front-end reverse proxy. 
	- It is essential for shielding the Gunicorn application server from direct public exposure, mitigating slow-client attacks, handling concurrent connections efficiently, and routing incoming HTTP traffic on port 80 to the internal backend.
	- Alternative: Apache HTTP Server.
- **Gunicorn**: 
	- We use Gunicorn as the WSGI HTTP Server to serve our Flask application. 
	- The built-in Flask server is not designed to handle concurrent requests efficiently or securely in production. Gunicorn solves this by utilizing a pre-fork worker model to handle multiple concurrent API requests.
	- Alternative: uWSGI.

#### Core Application Framework
- **Flask & Werkzeug**: 
	- Flask is the basic web framework for the application. It handles the HTTP request-response cycle, routing, and application configuration. Werkzeug is the underlying WSGI library that handles the low-level HTTP networking. 
	- They act as the backbone of the application, connecting web requests to the Python backend logic.
	- Alternative: FastAPI.
- **Flask-RESTful**: 
	- It's an extension for Flask that adds support for quickly building REST APIs. 
	- It simplifies API creation by automatically handling JSON serialization, request parsing, and HTTP method routing within dedicated Resource classes.
	- Alternative: FastAPI.

#### Data Management Layer
- **SQLAlchemy**: 
	- Flask-SQLAlchemy integrates SQLAlchemy into the Flask app. It enables interacting with the database using Python classes and objects instead of SQL queries. 
	- It abstracts the database engine and makes database queries easier to write.
	- Alternative: SQLModel.

#### Development, Documentation & Testing Tools
- **Swagger UI**: 
	- It's a mature framework to serve the API documentation and allows easy testing. 
	- Documentation allows other developers to explore the API, facilitating relevant future development.
	- Alternative: Postman interface docs.
- **Pytest**: 
	- It's for writing and executing unit and integration tests. 
	- It ensures that the code works as expected and helps catch regressions.
	- Alternative: Python unit test.
- **Click**: 
	- It's package for creating command-line interfaces. 
	- It allows developers to create custom setup scripts.
	- Alternative: Python argparse.

---

## Deployment

💻 Content that must be included in this section

You must deploy the Wep API in environment similar to the one proposed in Exercise 3 and show that is working      **TODO: SOFTWARE TO DELIVER IN THIS SECTION** **The code repository must contain:**

1. Scripts needed to setup the environment and deploy the web apit 
2. Software needed to create and maintain the certificates
3. A [README.md](app://obsidian.md/doc/README.md) file containing:
    - List of components that must be installed
    - How to setup the environment
    - How to deploy the web api into the environment
    - How to run the different tests to check that your environment is properly configure

**Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or created by AI.**

---

📝 _Do not need to write anything here. Deploy your API and include all necessary files in the repository_

---

# Use of AI

---

📝 If you have use AI during this deliverable, explain what tool/s you have used and how.

- Gemini, documentation: for interface request & response example generation
	- prompt: generate an example for every schema. (pasting)
- Gemini, documentation: for error code specific message examples (same status code may have different error messages in different interfaces).
	- prompt: according to the interface implementation (code pasting), add error code response message examples.
- Gemini, for deployment troubleshooting.
	- prompt: I deployed my project on the server, when I access it with (my-ip):10013, it shows a 404 Error.
- Gemini, generate automated update & deployment
	- prompt: write me a windows batch script that automatically fetches updates from the github main branch at regular intervals. after fetching, check if theres a hidden branch to determine if there are updates. if there are, fetch the updates and restarts docker; otherwise, wait 15 minutes and repeats the loop.

---

# Resources allocation

| **Task**                   | **Student**  | **Estimated time** |
| -------------------------- | ------------ | ------------------ |
| documentation completion 1 | Anqi Zhou    | 6h                 |
| dockerfile                 | Anqi Zhou    | 3h                 |
| deployment                 | Tianyi Liu   | 6h                 |
| documentation completion 2 | Tianyi Liu   | 5h                 |
| documentation completion 3 | Junxuan Ling | 3h                 |
