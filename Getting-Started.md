## Getting Started with the User Interface



## Getting Started with Swagger



## Getting Started with Postman

1. Install [Postman](https://www.postman.com/), you can either use it on the master machine or in your computer

1. Import on Postman the collection file **Presentations.postman_collection.json** located inside the repository to use as a guide

1. Configure the url with the correct **IP** and **PORT** of your Liquid Galaxy

1. Also inside the repository there is a file called **presentation.json**, in the file you can see the correct way of setting up the body of your request for upload, create and update routes and also a explanation of all the parameters a presentation has.

## Endpoints

CREATE  [POST]
> /presentation/create

UPLOAD  [POST]
> /storage/upload

DELETE  [DELETE]
> /presentation/delete/:id

GETALL  [GET]
> /presentation/getall

UPDATE  [PATCH]
> /presentation/update

EXECUTE [GET]
> /presentation/execute/:id

STOP    [GET]
> /presentation/stop

CLEAN_STORAGE   [GET]
> /storage/clean

IMPORT  [POST]
> /share/import

EXPORT  [GET]
> /share/export/:id

### Creating a presentation

1. When creating a presentation, the first thing you’ll have to send is the media you want. Go to the **UPLOAD** route and add the media on form-data just like explained below

* As when uploading files on postman you can’t be sure of the order you upload them, in our case, order is very important, so I recommend you upload one media at a time to make sure  you’re sending it to the correct place

* Sending a simple media, that shows only in one screen: in this case you don’t need to use the partner parameter

* Sending a media that appears in more than one screen (image): you have to add the partner screen (which is always the screen on the right). When you send the media, it will be cropped inside the API and each side will be sent to the correct lg

2. After using the upload route, you have to use the **CREATE** route to store the json that will be parsed by the API

* On the  **CREATE** route on postman, you’ll need to send a json via POST containing all required information for that presentation. Again, check out the **presentation.json** file inside the repository to get more info on how to build the json

* After having the json ready to go, if there is any field you won’t use, omit it. For example, if you’re not going to set up an image that will be divided in two screens, you don’t have to put the key “sharing” and “partner”.

* If everything goes well you’ll receive a status 201 in the response

### Get all presentations

You can use the **GETALL** route to retrieve all the presentations stored in the database

### Execute

On the **EXECUTE **route you can pass the **_id** of the presentation you want to run as a parameter on the path . If the presentation exists, you’ll receive a 202 status

### Delete

To delete a presentation just pass the **_id** of the desired document to the **DELETE** route, it will delete the document in the database and the local media storage of that presentation in all machines

### Stop a presentation in the middle of the execution

Use the **STOP** route, you don’t need to pass any values to this request.

### Clean storage

The **CLEAN** route cleans up the main storage of the API. When deleting a presentation you clean only the folder of that specific presentation, this route cleans the folder that has the first access to the media, that contains all media that has been sent to the API

### Update presentation

To update a presentation you have two steps to follow:

* Update the media, for that just use the **UPLOAD** route to send it again

* Update the json inside the database. To do that you can use the **UPDATE** route and a json containing two main keys: 
**id **- that holds the id of the doc you want to update
**data **- all the fields with the new values. This section follows the same structure as the one mentioned on **CREATE**, so make sure to have the json built just like that


