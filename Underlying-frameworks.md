# Flask - Web framework

[Flask is a lightweight WSGI web application framework. It is designed to make getting started quick and easy, with the ability to scale up to complex applications.](https://palletsprojects.com/p/flask/)

Our API server is based on the Flask framework due to it's lightweight nature, high extensibility, and vast community. While, unlike some similar frameworks, Flask does not natively support Web Sockets, this functionality is added in via Gevent.

# Gevent - Networking and concurrency

[gevent is a coroutine -based Python networking library that uses greenlet to provide a high-level synchronous API on top of the libev or libuv event loop.](http://www.gevent.org/)

LabThings heavily relies on Gevent for concurrency. Simultaneous requests, Web Socket connections, and background tasks all, by default, use Greenlets via the Gevent library.

Previously, Pythons standard Threading library was used for concurrency. However, this did not scale well to Web Sockets, and offered limited functionality around managing long-running tasks. Crucially, the *vast* majority of instrumentation control code is IO-bound, rather than CPU-bound. For example, reading a devices state, or waiting for it to physically change in some way, both involve waiting for some external or IO operation to complete. 

Rather than spawning an arbitrarily high number of native threads to handle requests, sockets, and tasks, we instead use "green" threads. A single native thread runs the application, but this thread is able to automatically switch between tasks during IO operations. For example, sending a request for a mechanical stage to move involves waiting times during both communication with the device (serial IO for example), and waiting for physical movement to complete. During both of these, the application can automatically switch back to handling requests and sending event updates to socket clients.

A disadvantage of this concurrency model is that code needs to be written "cooperatively". That is, functions need to voluntarily relinquish control during these asynchronous operations, to allow the event loop to continue working on other tasks. Fortunately, Gevent provides a comprehensive, widely supported, and extensively tested monkey-patching system. This allows existing synchronous code to automatically become cooperative. For the vast majority of LabThings users, this monkey-patching operation is recommended.

For CPU-bound functions, Gevent provides a Threadpool for spawning "true" native threads, which are fully supported by LabThings.

# Marshmallow - Object serialisation/deserialisation

The LabThings API relies on the conversion between arbitrary Python objects, and useful JSON representations of these objects. Marshmallow provides a simple framework for this conversion process.

It also introduces a standard set of data types that are used to define and parse expected arguments for API requests, and automatically generate full interactive API documentation.