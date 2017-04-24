# Idea Generation
At the start, I was trying to brainstorm ideas for the project. I wanted to try something new and saw that Ionic released Ionic 2 which is the newest version of the Ionic framework. The feedback from other students was that the newer version is easier and more simpler to create apps than the old version which I worked on in second year. I did some research on Ionic 2 and while googling around I found the MEAN (MongoDB, Express.js, Angular, Node.js) stack. There were various tutorials online on how to create Ionic 2 app with the MEAN stack implementation. One thing led to another and so I figured I could use Ionic 2 and the MEAN stack in my project. I wanted to keep it simple and decided to go with a review app. 

# Architecture
The MEAN stack are all JavaScript technologies that work together to allow you create an application with a frontend and a backend. MongoDB will be the database used to store the game reviews from the Ionic app. Express will be used to create a REST API. REST stands for Representaional State Transfer and API stands for Application Programming Interface. A RESTful API uses HTTP (Hyper Text Transfer Protocol) protocol in order for a client and server to communicate to each another. RESTful API takes advantage of HTTP methodologies. GET is used to retrieve a resource such as the reviews stored in the database, PUT is used to change the state of or update a resource, which can be an object or file. POST is used to post information from client to server such as created reviews from the user to the database and DELETE to allow user to delete a review. Ionic 2 will used to create the application on the frontend while Node will be the server which will sit between the frontend of the application and the MongoDB database.

Example shown, except the client side will be Ionic 2 application.
![](http://www.codeproject.com/KB/Nodejs/1070392/globalArchitecture.png)


# Why Ionic 2?

### Components and Directives
In Ionic 1 and angular 1, there were controllers and $scope which were difficult and complex sometimes when working on ionic apps. Angular 2 has replaced controllers and scope with components and directives. Components are directives with a template.  In Angular 2 everything is a component. Components are the main way to build and specify elements and logic on the page. All the code related to a component gets packaged together and separately from other components. Directives changes the appearance or behavior of the DOM (Document Object Model) element.

### Dependency Injection
New and improved dependency injection model in Angular2 opens more opportunities for component/object-based work. The dependency injection consists of 3 parts. 1. The injector which contains the API's to inject the dependencies and make dependency injection available. 2. Bindings make it possible for dependencies to be named.  3. The actual dependencies of the object are generated so they can be injected. A special application of dependency injection is HTTP. A HTTP object can be injected. On this object operations can be performed.

### TypeScript
TypeScript is a form of JavaScript which knows types and classes and can be compiled to JavaScript. TypeScript includes many aspects of object orientation such as inheritance and interfaces. Angular2 uses TypeScript because of its functionality and its libraries can be used e.g. you can use the MongDB interface because it already has a connector in TypeScript.