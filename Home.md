Welcome to the theseus wiki!

# Developing

## Abstraction

Abstraction is hiding complex processes so developers only have to think about the input and output. Functions and classes are abstractions:
- when using `print("Hello World!")`, you only need to know the input (string) and output (print to terminal)
- when we write a function `def add(num_1, num_2)` we are creating an abstraction

<img width="661" height="302" alt="image" src="https://github.com/user-attachments/assets/8f3e7ca4-612b-4ffc-9b32-823a1c798611" />

## Classes & Objects

A class is a blueprint that has fields and methods to create an object. Most external libraries store important attributes and methods inside a class. As developers, most of the time we only need to be familiar with the class a library provides, its attributes, and its methods.

## Libraries and Frameworks

A library is a collection of prewritten code (functions, classes, variables) that other developers can use, e.g. `import numpy` means we want to use the library and `numpy.array([1,2,3])` means we are using the `array()` method of the `numpy` library.

A framework is also pre-written code but it wraps around our code. The framework code has pre-defined inputs and structure so developers only need to know how to process the input and create an output. For example, Laravel is a framework that already handles input from the browser (`wwww.example.com/login`) and structure (Model-View-Controller). Developers only write functions that Laravel runs when it receives `www.example.com`.

**Our code calls a library, a framework calls our code**.

## Frontend vs Backend

The frontend and backend of Theseus communicate using HTTP messages. HTTP messages are used to exchange data between the frontend and the backend. There are two types of messages: **requests** sent by the frontend to trigger an action on the backend, and responses, the answer that the backend sends in **response** to a request.

<img width="1309" height="502" alt="image" src="https://github.com/user-attachments/assets/4b3891b0-8b9e-4695-8805-ca2d28732808" />


### URL

The URL is sent by the frontend and tells the backend where the HTTP request will go. For example, in `www.theseus.com/greet' the frontend is sending an HTTP request to our web app `www.theseus.com` to the path '/greet'.

### HTTP requests

There are many types of HTTP requests but developemnt will most often use POST or GET requests.

A GET request is a HTTP message sent by the frontend when it wants to *ask for data* from the backend. It can also send data in the query string, a key-value store like dictionary, e.g. `/get_document?document_name="Final Thesis Paper"`. *As backend developers, we only need to be familiar with the path and query string*.

A POST request is an HTTP message sent by the frontend when it wants to *send data* to the backend. It holds the data as JSON. 

### HTTP responses

An HTTP response is sent by the backend to the frontend in response to an HTTP request. It has a status code and, optionally, data.

Code | Name | Meaning
--- | --- | ---
200 | OK | Request succeeded
201 | Created | Resource created
204 | No Content | Success, no body returned
301 | Moved Permanently | Resource permanently relocated
302 | Found | Temporary redirect
304 | Not Modified | Cached version still valid
400 | Bad Request | Malformed request
401 | Unauthorized | Authentication required or failed
403 | Forbidden | Authenticated, but not permitted
404 | Not Found | Resource doesn't exist
405 | Method Not Allowed | HTTP method not supported
409 | Conflict | State conflict with the resource
422 | Unprocessable Entity | Valid syntax, invalid semantics
429 | Too Many Requests | Rate limit exceeded
500 | Internal Server Error | Generic server failure
502 | Bad Gateway | Invalid upstream response
503 | Service Unavailable | Server overloaded or down
504 | Gateway Timeout | Upstream did not respond in time

### JSON

When the frontend asks for or sends data, it will be in the JSON text format. Simply, it is a key-value store, most similar to a dictionary.

```json
{
    "key": "value"
    "document_name": "Document1"
    "document_id": 1
}
```
**The backend will send and receive data from the frontend in JSON**.

## [Flask](https://flask.palletsprojects.com/en/stable/)

Flask is the framework that Theseus backend uses.

The code block below receives an HTTP request (`www.example.com/greet') and Flask calls the function `greet()`.

```python
#

@app.get('/greet')
def greet():
    return jsonify(message="Hello World!"), 200
```
Important objects and functions to note:
- `@app.get()` = a decorator function that **only accepts GET requests** and runs the function under it. Its input is the URL path, e.g. `/get_documents`.
- `@app.post = a decorator function that **only accepts POST requests** and runs the function under it. Its input is the URL path, e.g. `/save_document`
- `@app.route` = a decorator function that **accepts all kinds of HTTP requests**. Its input is the URL path and method parameter that accepts a list of the HTTP request type, e.g. `app.route('/save_document', methods=['POST']`
- `request` = an object containing the HTTP request data: path, optional query string for GET requests, or optional data as JSON for POST requests.
- `request.args` = access the query string of a GET request as a Python dictionary.
- 'request.get_json()` = access the JSON data of a POST request as a Python dictionary.
- `jsonify()` = flask function that turns key and value pairs to the JSON format.

# ChromaDB

# Chunking strategy

# Git and Dulwich