Lab 2 - Message Server
======================

## Due Wednesday, Feb 8, 2017 - 5:00pm

For this assignment you will build a basic HTTP server. The goals of this assignment are as follows:

1. Become familiar with sockets, HTTP, JSON and web service specifications.
2. Implement a simple RESTful API to respond to client HTTP requests.

## Getting Started

Begin by familiarizing yourself with the [HTTP Request](https://www.w3.org/Protocols/rfc2616/rfc2616-sec5.html) and [HTTP Response](https://www.w3.org/Protocols/rfc2616/rfc2616-sec6.html) specifications.

*Note, if you have previously implemented an HTTP server using raw sockets and feel comfortable with HTTP and network communication you may see the professor for an alternate assignment. You will first need to demonstrate your existing server during office hour. If approved, you may instead complete an assignment that uses existing libraries to implement a client/server application that uses [websockets](https://en.wikipedia.org/wiki/WebSocket). Keep in mind that you will still need to modify your existing server to support this functionality for your project.*

## Requirements

1. It is expected that you will use Java for this assignment. If you strongly prefer to use another language speak with me during office hours and I will consider your request.
2. You must use raw Sockets for this assignment.
3. You may not use any libraries for parsing HTTP messages. This includes the start-line, the headers, and the body of the message.
4. You only need to support HTTP GET requests.
5. Your basic server must be application independent. None of the code used to parse HTTP messages, etc, should be specific to the messaging application.
6. Your server must be multithreaded. You will use up to 10 threads to process incoming requests concurrently.
7. You do *not* need to persist the data. It is up to you to design an in-memory data structure to store messages that have been posted.
8. You only need to support HTTP/1.0 functionality. 

### Server Behavior

#### HTTP Methods

`GET` is the only HTTP method your server will support. If a client request specifies any other method (e.g., POST, PUT, DELETE) return a `405 - Method Not Allowed`.

#### APIs

Only the following APIs will be supported. The response to a request for any other API endpoint will be `404 - Not Found`.

You do **not** need to implement tokens of any kind nor do you need to support user accounts at this point. 

**`/api/chat.postMessage`**

Posts a message to a given channel. 
- Example: `http://localhost:1024/api/chat.postMessage?channel=apitesting&text=message`
- The following parameters are required. If any parameter is missing return a `404 - Not Found`.
  * `channel` - the name of the channel in which to post the message
  * `text` - the text of the message to post
- If the message is posted successfully the server will return a `200 - OK` with the following JSON contents. If the server encounters a problem then the value of `success` will be false.
- If the channel does not exist, create the channel.

```json
{
	"success":true,
}
```

**`/api/channels.history`**

Retrieve a list of all messages ever posted to a given channel
- Example: `http://localhost:1024/api/channels.history?channel=apitesting`
- The following parameters are required. If any parameter is missing return a `404 - Not Found`.
  * `channel` - the name of the channel for which to retrieve the history
- If the messages are retrieved is posted successfully the server will return a `200 - OK` with the following JSON contents. If the server encounters a problem, or if the channel does not exist, then the value of `success` will be false. It is expected that the messages will be ordered chronologically from oldest to newest. 
```json
{  
   "success":true,
   "messages":[  
      "message 1",
      "message 2",
      "message 3"
   ]
}
```

### Grading

You are expected to implement your own test suite for this assignment. You may use curl and/or a web browser for initial testing. 

Part of your grade will also be dependent on your design. You are expected to have a well-designed program with modular classes that could be reused in other programs. Students with the top designs will be invited (not required) to show their designs to the class during lecture for extra credit. If you are interested in being considered for this opportunity please note that in a comment above your main method.

You are always invited to see me during office hours *before* your submission is due to review your code. I'll be happy to provide feedback and suggestions.

## Submission

To set up your private lab 2 repository visit: [https://classroom.github.com/assignment-invitations/0dfd505d36fe7caaeeafa95f89f0ae2b](https://classroom.github.com/assignment-invitations/0dfd505d36fe7caaeeafa95f89f0ae2b)

Your work must be submitted in your github repository in **`lab2-<username>`**, for example `lab2-srollins`.

By the deadline, your server must be running on the microcloud [node/port assigned to you](https://github.com/CS682-S17/assignments/wiki/Microcloud-Assignments). I will use curl/a browser to test your running program. Make sure your server will continue running, even after you log out of the node! I recommend you learn a bit about [nohup](http://linux.101hacks.com/unix/nohup-command/).

Also, see [running remotely](https://github.com/CS601-F15/lectures/blob/master/Notes/microcloud.md) for more information. 

Work submitted in misnamed directories may earn a 0. Servers that are not live when I grade the assignment may also earn a 0.

## Academic Dishonesty

Any work you submit is expected to be your own original work. If you use any web resources in developing your code you are strongly advised to cite those resources. The URL in a comment in your code is fine. If I google even a single line of uncited code and find it on the internet you may get a 0 on the assignment or an F in the class. 
