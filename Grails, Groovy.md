tutorials: 

http://www.vogella.com/tutorials/Grails/article.html

http://www.vogella.com/tutorials/Groovy/article.html

To create a Grails application you first need to familiarize yourself with the usage of the grails command which is used in the following manner:

    grails [command name]

Run create-app to create an application:

    grails create-app helloworld

This will create a new directory inside the current one that contains the project. Navigate to this directory in your console:

    cd helloworld

Let's now take the new project and turn it into the classic "Hello world!" example. First, change into the "helloworld" directory you just created and start the Grails interactive console:
    
    $ cd helloworld
    $ grails

What we want is a simple page that just prints the message "Hello World!" to the browser. In Grails, whenever you want a new page you just create a new controller action for it. Since we don't yet have a controller, let's create one now with the create-controller command:

    grails> create-controller hello

To see your application in action, you just need to start up a server with another command called run-app:

    grails> run-app

This will start an embedded server on port 8080 that hosts your application. You should now be able to access your application at the URL http://localhost:8080/helloworld/

# App Example

    grails
    grails> create-domain-class org.example.Book
    grails> create-domain-class org.example.Author
    grails> open application.properties

    grails> create-scaffold-controller org.example.Book
    grails> create-scaffold-controller org.example.Author
    grails> run-app





