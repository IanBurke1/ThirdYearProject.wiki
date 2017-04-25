# Idea Generation
At the start, I was trying to brainstorm ideas for the project. I wanted to try something new and saw that Ionic released Ionic 2 which is the newest version of the Ionic framework. The feedback from other students was that the newer version is easier and more simpler to create apps than the old version which I worked on in second year. I did some research on Ionic 2 and while googling around I found the MEAN (MongoDB, Express.js, Angular, Node.js) stack. There were various tutorials online on how to create Ionic 2 app with the MEAN stack implementation. One thing led to another and so I figured I could use Ionic 2 and the MEAN stack in my project. I wanted to keep it simple and decided to go with a review app. 

# Architecture
## MEAN stack
The MEAN stack are all JavaScript technologies that work together to allow you create an application with a frontend and a backend. [MongoDB](https://www.mongodb.com/) will be the database used to store the game reviews from the Ionic app. [Express](https://expressjs.com/) will be used to create a REST API. REST stands for Representaional State Transfer and API stands for Application Programming Interface. A RESTful API uses [HTTP](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol) (Hyper Text Transfer Protocol) protocol in order for a client and server to communicate to each another. RESTful API takes advantage of HTTP methodologies. GET is used to retrieve a resource such as the reviews stored in the database, PUT is used to change the state of or update a resource, which can be an object or file. POST is used to post information from client to server such as created reviews from the user to the database and DELETE to allow user to delete a review. Ionic 2 will used to create the application on the frontend while Node will be the server which will sit between the frontend of the application and the MongoDB database.

Example shown, except the client side will be Ionic 2 application.
![](http://www.codeproject.com/KB/Nodejs/1070392/globalArchitecture.png)

The Node server interacts with MongoDB database using [Mongoose](http://mongoosejs.com/). Mongoose is an object modelling package for Node. It wraps up the data posted from the Ionic app and adds it to MongoDB database and the same goes for retrieval. 

## Ionic providers
Providers create a service that provides functionality to your application. The role of a provider might include things like fetching data from a server, perform operations on data and data sharing. A provider abstracts the functionality away from specific components in Ionic. Using a provider makes the code base more maintainable and manageable. Providers use dependency injection to inject the provider in the constructor of any component that is using it. I have used the provider service in the ionic app to fetch data from the server, post data to the server and delete data.


