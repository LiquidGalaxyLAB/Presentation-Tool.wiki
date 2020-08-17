## General flow

![basic structure](https://github.com/LiquidGalaxyLAB/Presentation-Tool/blob/master/docs/BASICSTRUCTURE.png)

The user interface is a web application and it connects with the API by HTTP requests, sending and retrieving information to the back-end endpoints. It can be opened in different devices that are in the same network (cell phones, tablets, desktops and laptops) on a simple browser. 

The back-end server is located inside the master machine of the Liquid Galaxy, there is a Node.js express HTTP server that is connect to a MongoDB database. The API endpoints receive the requests from the web app and trigger the parser functions, that are considered the heart of the API due to the fact it controls all actions that the API performs, from CRUD operations with the presentations to managing the execution scripts that will be performing actions directly to the Liquid Galaxy's shell.

When talking about executing a presentation for example, the users select the presentation they want on the user interface, then the id of this presentation is sent via HTTP request, it's received by the execute endpoint that retrieves the presentation from the database and triggers the execute function on the parser, that is responsible to manage the exact time and place to execute each bash media execution script. 

The scripts receives all the parameters given by the API, including which LG screen should do the action and in what position, so when the action is for a slave, it auto connects to the selected slave by SSH.

To make sure all parts are connected and know exactly what is happening, the control of errors and responses was highly though and is a very important part of the project. 

## Requisites

* MongoDB Community - The database of the project to store the presentation objects in documents. MongoDB was chosen due to its NoSQL document oriented approach. As the presentation object follows the json notation, the format used by Mongo on its documents makes it easier to just get the document and use it in the Nodejs server, no extra parsers are needed as both formats are pretty similar and Javascript can deal with them pretty well. 

### Nodejs, npm and nodemon

### FEH and MPV

### ImageMagick

### 

## How it works: API

### Endpoints and router

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Aenean sit amet blandit nisl, vel mollis tellus. Ut a augue odio. Suspendisse potenti. Suspendisse potenti. Curabitur porta nunc nec massa porta semper. Aenean porttitor et sapien non auctor. Phasellus sed lobortis quam. Aenean egestas euismod urna ut congue. Nunc ornare orci massa, non dapibus ex pretium sit amet. Sed tincidunt enim risus, sit amet porttitor tortor consequat quis. Nam at efficitur lacus, quis tempus elit. Nulla faucibus turpis vitae dolor volutpat, a pretium ligula suscipit. Donec at ante at neque sodales fringilla.

### Parser structure

#### The presentation json

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Aenean sit amet blandit nisl, vel mollis tellus. Ut a augue odio. Suspendisse potenti. Suspendisse potenti. Curabitur porta nunc nec massa porta semper. Aenean porttitor et sapien non auctor. Phasellus sed lobortis quam. 

#### The media storage method

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Aenean sit amet blandit nisl, vel mollis tellus. Ut a augue odio. Suspendisse potenti. Suspendisse potenti. Curabitur porta nunc nec massa porta semper. Aenean porttitor et sapien non auctor. Phasellus sed lobortis quam. 

### Database schema

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Aenean sit amet blandit nisl, vel mollis tellus. Ut a augue odio. Suspendisse potenti. Suspendisse potenti. Curabitur porta nunc nec massa porta semper. Aenean porttitor et sapien non auctor. Phasellus sed lobortis quam. Aenean egestas euismod urna ut congue. Nunc ornare orci massa, non dapibus ex pretium sit amet. Sed tincidunt enim risus, sit amet porttitor tortor consequat quis. Nam at efficitur lacus, quis tempus elit. Nulla faucibus turpis vitae dolor volutpat, a pretium ligula suscipit. Donec at ante at neque sodales fringilla.

## How it works: Liquid Galaxy

## How it works: User Interface

