Welcome to the vivid-streets wiki!

I'll try to give an overview on the tech stack.

## The program consists of three parts:

### The Database

We are using a NoSQL database called mongoDB, the software is free and compatible to a lot of cloud service provider. It is scalable and requires no big setup. Data is stored in key-value pairs and it's not necessary to define table schemas beforehand, therefore allows us to add and remove features on the fly.

### The Backend

We are using flask (a Python library) as a backend which allows us to program a REST API which allows us to create, read, update and delete functions to manage our database. 

### The Frontend

We are using react (A JavaScript/Node library) as a frontend which allows us to generate a website which can be viewed from any device and plays nice with REST APIs to display and manage data.

## Docker

Is a tool that allows us to work in a self-contained infrastructure that can at some point be pushed onto a server.