Welcome to the theseus wiki!

# Developing

## Abstraction

Abstraction is hiding complex processes so developers only have to think about the input and output. Functions and classes are abstractions:
- when using `print("Hello World!")`, you only need to know the input (string) and output (print to terminal)
- when we write a function `def add(num_1, num_2)` we are creating an abstraction

<img width="661" height="302" alt="image" src="https://github.com/user-attachments/assets/8f3e7ca4-612b-4ffc-9b32-823a1c798611" />

# Libraries and Frameworks

A library is a collection of prewritten code that other developers can use, e.g. `import numpy` means we want to use the library and `numpy.array([1,2,3])` means we are using the `array()` method of the `numpy` library.

A framework is also pre-written code but it wraps around our code. The framework code has pre-defined inputs and structure so developers only need to know how to process the input and create an output. For example, Laravel is a framework that already handles input from the browser (`wwww.example.com/login`) and structure (Model-View-Controller). Developers only write functions that Laravel runs when it receives `www.example.com`.

**We call the library, framework calls our code**.

# Frontend vs Backend

The frontend and backend of Theseus communicate using HTTP messages. HTTP messages are the mechanism used to exchange data between a server and a client in the HTTP protocol. There are two types of messages: requests sent by the client to trigger an action on the server, and responses, the answer that the server sends in response to a request.

## HTTP requests

There are many types of HTTP requests but developemnt will most often use POST or GET requests.

- GET requests: frontend **asks for data**, backend sends requested data.
- POST request: frontend **sends data**, backend returns result using input data.

## HTTP responses



## JSON

JSON is the 

# [Flask](https://flask.palletsprojects.com/en/stable/)

Flask is the framework that Theseus backend uses.

The code block below receives an HTTP request (`www.example.com/greet') and Flask calls the function `greet()`.

```python
@app.get('/greet')
def greet():
    return "Hello World!"
```