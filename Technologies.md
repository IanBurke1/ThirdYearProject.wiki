# Ionic
[Ionic](https://ionicframework.com/) is the world's most popular cross-platform mobile development technology. Ionic is an HTML5 mobile app development framework targeted at building hybrid mobile apps. [Hybrid apps](http://developer.telerik.com/featured/what-is-a-hybrid-mobile-app/) are essentially small websites running in a browser shell in an app that have access to the native platform layer i.e. Ios, Android and Windows. Speed of development and access to 3rd party code are some of the many benefits of hybrid apps. Ionic acts as the front-end UI (User interface) framework that handles all of the design and UI interactions. Similar to Bootstrap with a broad range to common native mobile components, animations and design features. 

Ionic is built on top of [AngularJS](https://angularjs.org/) and [Apache Cordova](https://cordova.apache.org/). Ionic 2.0.0 was released in 2017, with improved performance and reduced the complexity of the code making it easier to create apps. Ionic 3.0.0 is currently being released followed by angular 4.

![](https://cloud.githubusercontent.com/assets/22341150/25317331/df89572e-286e-11e7-8034-1d1770fb7d0f.PNG)

# Why Ionic 2?

### Components and Directives
In Ionic 1 and angular 1, there were controllers and $scope which were difficult and complex sometimes when working on ionic apps. Angular 2 has replaced controllers and scope with components and directives. Components are directives with a template.  In Angular 2 everything is a component. Components are the main way to build and specify elements and logic on the page. All the code related to a component gets packaged together and separately from other components. Directives changes the appearance or behavior of the DOM (Document Object Model) element.

### Dependency Injection
New and improved dependency injection model in Angular2 opens more opportunities for component/object-based work. The dependency injection consists of 3 parts. 1. The injector which contains the API's to inject the dependencies and make dependency injection available. 2. Bindings make it possible for dependencies to be named.  3. The actual dependencies of the object are generated so they can be injected. A special application of dependency injection is HTTP. A HTTP object can be injected. On this object operations can be performed.

### TypeScript
TypeScript is a form of JavaScript which knows types and classes and can be compiled to JavaScript. TypeScript includes many aspects of object orientation such as inheritance and interfaces. Angular2 uses TypeScript because of its functionality and its libraries can be used e.g. you can use the MongDB interface because it already has a connector in TypeScript.

# MEAN Stack
MEAN is an acronym which stands for [MongoDB](https://www.mongodb.com/), [Express](https://expressjs.com/), [Angularjs](https://angular.io/) and [Nodejs](https://nodejs.org/en/). The MEAN stack is a collection of javascript based technologies used to develop web applications. Nodejs and Express is used to build the server. The Angular app will make http calls to the server to retrieve/POST data. The server will hook up to a Mongo Database. There are two sides to the stack, the front-end and the back-end. The only thing connecting the two ends will be HTTP calls. So you will build the server/database totally separate and different than the front end. MEAN is full stack javascript.
![](https://cask.scotch.io/2013/11/mean.jpg)

# MongoDB
[MongoDB](https://www.mongodb.com/) is one of the most popular open source NoSQL database that uses a document-oriented data model. It stores data in JSON (JavaScript Object Notation) like documents. It is non-relational database with dynamic schema. MongoDB is horizontally scalable and easy for both the developers and administrators to manage. MongoDB is written in C++ and is currently being used by some big companies like Google, Facebook, Cisco, Ebay and SAP.
### *NoSQL databases* 
A NoSQL (non SQL) database provides a mechanism for storage and retrieval of data which is modeled differently using document based, key-value pairs and graphs than a relational database that uses tables and rows with standard schema definitions which it needs to adhere to. It is an alternative to the Structured Query Language (SQL). NoSQL databases are increasingly used for big data especially large sets of distributed data and real-time web applications. NoSQL is still a relatively young technology without the set of standards that SQL databases like MySQL offer.
![](https://docs.mongodb.com/manual/_images/crud-annotated-document.bakedsvg.svg)

# Express
[Express](https://expressjs.com/) is an minimal and flexible Node.js web application framework that provides a robust set of features for web and mobile applications. Express helps organise your web application into an MVC (Model View Controller) architecture on the server side. Basically it helps you manage everything from routes to handling requests and views. Express is compared to Ruby on Rails.

![](https://developer.chrome.com/static/images/mvc.png)

# Angular2
[Angular](https://angular.io/) also referred to angularJS, is a JavaScript-based open source front-end web application framework which is structural for dynamic web apps. It lets you use HTML (Hyper Text Mark-up Language) as your template language and lets you extend HTML's syntax to express your application's components clearly. Angular uses data binding (sync data between the model and the view) and dependency injection (Creates and wires objects and functions) to eliminate much of the code you would otherwise have to write. This all happens within the browser, making Angular an ideal partner with any server technology. 

AngularJS teaches the browser new syntax through a construct called directives. Examples include:
- Data binding {{}}.
- DOM (Document Object Model) control structures for repeating, showing and hiding DOM fragments.
- Support for forms and form validation.
- Attaching new behaviour to DOM elements, such as DOM event handling.
- Grouping of HTML into reusable components.

AngularJS was built with the CRUD (Create, Read, Update, Delete) application in mind. CRUD applications represent the majority of web applications. The CRUD functions are the user interfaces to databases, as they permit users to create, view, modify and alter data. Games and GUI editors are examples of applications with intensive and tricky DOM manipulation.

# Node.js
[Node.js](https://nodejs.org/en/) is an open source, cross platform Javascript runtime environment for executing JavaScript code server-side. It is built on Google Chrome's V8 JavaScript runtime for easily building fast and scalable network applications. Node.js uses an event-driven, non-blocking I/O (input/output) model that makes it lightweight and efficient, perfect for data-intensive real time applications that run across distributed devices.

![](https://i.stack.imgur.com/OODYR.png)

## NPM (Node Package Manager)
[Npm](https://www.npmjs.com/) comes by default with every Node.js installation. Npm makes it easy for JavaScript developers to share the code that they've created to solve particular problems, and for other developers to reuse that code in their own applications. These bits of code are called packages, or sometimes modules. These are reusable components available through easy installation via an online repository, with version and dependency management. A full list of packaged modules can be found on the npm website, or accessed using the npm CLI (Command Line Interface) tool that automatically gets installed with Node.js.