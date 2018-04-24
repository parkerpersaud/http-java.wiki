## Scope of Http-Server Project 

**Supported requests: **
* GET
* POST
* PUT
* DELETE 

**Features**: Basic authorization & Query Parameters

**Basic Authorization credentials: **
* username: admin 
* password: chicago32

**Special routes: **
* `/parse` which supports query parameters
* `/redirectme` which will redirect you back to root 

**Without a directory: **
If you do not pass in a directory the root page will display "Hello World". 

**With a directory: **
If a requested directory contains an `index.html` file it will be served otherwise the directory listing will be served. 


### UML Diagrams 
Two UML diagrams are served in the directory `/files/UML`. Here you will find a class diagram and package diagram illustrating the entire project. 
