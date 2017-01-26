Lab 1 - Slack Client
====================

## Due Wednesday, Feb 1, 2017 - 5:00pm

For this assignment you will build a very simple [Slack](https://slack.com/) web client. The goals of this assignment are as follows:

1. Become familiar with reading and using documentation for Web APIs.
2. Implement a simple program to demonstrate that CS 682 is the right place for you!
3. Practice using a RESTful API, including making HTTP requests and processing JSON replies.

## Getting Started

Begin by familiarizing yourself with the [Slack API](https://api.slack.com/). Your goal is to make sure you are comfortable reading and understanding this kind of documentation, so don't just google to try to find snippets of code that do things similar to what you are required to implement.

You may use [Test Tokens](https://api.slack.com/docs/oauth-test-tokens) for this assignment. The OAuth flow is a better solution, but more complicated and not what I want you to focus on for this lab.

## Requirements

It is expected that you will use Java for this assignment. If you strongly prefer to use another language speak with me during office hours and I will consider your request.

Your client will support two operations:

1. GETUSERS - List IDs of all users who have posted to a given channel.
2. POST - Post a new message to a given channel.

The user will provide command line parameters as specified below to indicate which operation will be performed and any parameters necessary for the operation. Each run of your program will perform only one operation.

### General

1. The `main` method of your program must be specified in a class called `MySlackBot`. This class must be in the default package.
2. The *only* third-party library you may use is [`GSON`](https://github.com/google/gson) for JSON parsing. I will use GSON v. 2.8.0 when compiling and running your programs. No other libraries may be used.
3. Your program must accept the command line parameters in any order.

### GETUSERS

A valid GETUSERS operation will be executed as follows:

```
java MySlackBot -token <token> -getusers -channel <channel_name>
```

- The value following the `-token` flag will be the token provided by the Test token generator.
- The `-getusers` flag simply specifies that that is the desired operation.
- The value following the `-channel` flag will be the channel *name*, e.g., random or apitesting. Note that some API methods may require you to translate from the channel *name* to the channel *ID*.

### POST

A valid POST operation will be executed as follows:

```
java MySlackBot -token <token> -post <message> -channel <channel_name>
```

- The value following the `-token` flag will be the token provided by the Test token generator.
- The `-post` flag specifies that that is the desired operation and the value following is the message the user wishes to post. You may assume this value will be enclosed in quotation marks.
- The value following the `-channel` flag will be the channel *name*, e.g., random or apitesting. Note that some API methods may require you to translate from the channel *name* to the channel *ID*.

### Grading

At minimum, your program must pass the following tests:

1. Behaves correctly if given correct input.
2. Behaves correctly if arguments are out of order.
3. Handles multi-word post messages.
4. Handles erroneous arguments.
5. Handles bad token.
6. Handles bad channel name.

Part of your grade will also be dependent on your design. You are expected to have a well-designed program with modular classes that could be reused in other programs (e.g., an argument parser). Students with the top designs will be invited (not required) to show their designs to the class during lecture for extra credit. If you are interested in being considered for this opportunity please note that in a comment above your main method.

You are always invited to see me during office hours *before* your submission is due to review your code. I'll be happy to provide feedback and suggestions.

## Submission

To set up your private lab 1 repository visit this link: [https://classroom.github.com/assignment-invitations/82c8d0fd5f6f438f4d973034b70c9b5d](https://classroom.github.com/assignment-invitations/82c8d0fd5f6f438f4d973034b70c9b5d) 

Your work must be submitted in your github repository in **`<username>-lab1`**, for example `srollins-lab1`. 

You *must* package your compiled code into a `jar` file that contains all `class` files required to run your program as described above. That `jar` file must be named `slackbot.jar` and be located inside of your `lab1` directory, for example `srollins-lab1/slackbot.jar`. 

Work submitted in misnamed directories may earn a 0.

## Academic Dishonesty

Any work you submit is expected to be your own original work. If you use any web resources in developing your code you are strongly advised to cite those resources. The URL in a comment in your code is fine. If I google even a single line of uncited code and find it on the internet you may get a 0 on the assignment or an F in the class. 
