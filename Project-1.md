
## Due Friday March 3, 2017

*This assignment description is incomplete. Please do not begin work on the project until this disclaimer is removed.*

*Demonstrations must be complete by 5pm.*

For Project 1 you will implement version 1 of a Slack-like messaging service. Your service will extend Lab 2 to use a two-tier architecture. The front end web servers will respond to client web requests. The the back end data server will provide a centralized storage service that responds to requests from the front ends.

Your service will provide minimal functionality. There will be no users accounts. Users can post messages to a channel that will be automatically created if it does not exist; retrieve a history of all messages from a channel; star a specific message; and retrieve starred messages from a given channel.

During class we will design the API and data formats you will be required to use for communication. 

## Requirements

![https://raw.githubusercontent.com/CS682-S17/notes/master/images/project1.jpg](https://raw.githubusercontent.com/CS682-S17/notes/master/images/project1.jpg)

1. You must use a two-layer architecture as shown above.
2. The data server must **correctly handle concurrent requests to read and write data** and must **support concurrent reads** of the data.
3. The web server API must support the following:
 - Post a message to a channel. If the channel does not exist it will be created.
 - Retrieve a history of all messages from a given channel.
 - Add a star to a specific message.
 - Retrieve all starred messages from a given channel.
4. The web server must maintain a cache. At minimum, the web server will cache the results of requests to retrieve starred messages for a given channel and will reply to a client request with cached data **if it is fresh**. If the cached data is not fresh the web server will fetch the most recent data from the data server before replying to the client.

## Caching

It is recommended you use logical timestamps to implement caching. A logical timestamp is essentially a version number for your data. Each time a web server saves a new message on the server, the timestamp will be updated. When a web server executes a read for starred messages it should also be provided with the timestamp at the time the result is calculated. If the web server receives another read request before the data is updated again, for example by another web server, then it can reply with the cached data.

## Submission Requirements

To set up your private project repository visit this link: [https://classroom.github.com/assignment-invitations/8993b806daac4dc564d031032e4456ae](https://classroom.github.com/assignment-invitations/8993b806daac4dc564d031032e4456ae)

Before your demonstration, all code must be checked in to your repository.

On or before March 3 you are required to schedule a demonstration of your project. I will provide a signup schedule later. During your demonstration you will be asked to do the following:

1. Run at least two instances of your web server on two microcloud nodes.
2. Run your data server on a third microcloud node.
3. Demonstrate the following test cases. *Be prepared with an appropriate test client!*
 - Several correctly formatted requests to post messages sent to each web server.
 - Several correctly formatted requests to retrieve history from each web server.
 - Several correctly formatted requests to star messages.
 - Several correctly formatted requests to retrieve starred messages, including at least one that is able to retrieve data from the cache and one that must hit the data server.
 - Incorrectly formatted requests.
4. Provide an overview of your code design.
5. Discuss your implementation and answer specific questions about any portion of your code.

## Academic Dishonesty

Any work you submit is expected to be your own original work. If you use any web resources in developing your code you are strongly advised to cite those resources. The URL in a comment in your code is fine. If I google even a single line of uncited code and find it on the internet you may get a 0 on the assignment or an F in the class. 
