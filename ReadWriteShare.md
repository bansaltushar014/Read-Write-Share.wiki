## About 

This application is to read write and share the content. On this platform users can signup via different authenticators like Google, Facebook, or Own created JWT token API. It has group chatting feature which allows user to chat with the online users at that time.

## Technology 

* Nodejs 
* Express
* Mongo 

## How to Start

git clone https://github.com/bansaltushar014/Read-Write-Share.git <br>
cd Read-Write-Share <br>
npm install  <br>
cd JWT_microservice <br>
npm install <br>
cd .. <br>
npm start

## Project Structure

### App_api 

### bin

### JWT_microservice

This is the microservice that I created for the authorization. Here I am using the JWT token for the authentication. The same service provided by Google or Facebook. That authentication is done via session authentication, here it is cookie authentication. Particular token is stored in the cookie. 

This project run at a different port, as it is created as a microservice. 

### modal 

#### chat.js 
To define the schema of chat. 

#### connection.js 
It is to define the connection with the Mlab

#### profile.js 
It is to define the schema of content that the user can upload. While uploading the image, the user needs to give content as well.

#### signup.js 
To define the schema of the user who will signup in the application. 

### public 

#### js
Inside the js file, there are three files homepage.js, main.js, and socket.js. homepage.js has a script for the moving words at the frontPage. main.js has a script to send the message with the name. socket.js has a script to send and receive msg. 

#### uploads
It has all the files that have been uploaded. 

### routes

#### index.js 
It loads the first page

#### profile.js 
It is to upload the image and content done by the user. 

#### saveChat.js 
It is to save the chat when chat is sent or received. It exports two functions sender and receiver. 

#### socket.js 
It has the io connection where it set the connection and uses the saveChat.js for saving 

#### upload.js
It does the validation of the uploaded file in terms of extension. 

#### user.js 
It has the routes of the files

### views
It contains the ejs files of the application. 

