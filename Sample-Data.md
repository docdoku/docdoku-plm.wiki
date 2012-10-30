# Loaders #

Once installed, your system may look quite empty. If you can easily add artifacts to the Document Management module, you wish to import some models to the Product Structure management tool.

So, we create 
Edit the file docdoku-client/src/test/resources/com/docdoku/loaders/config.properties:

    login = florent
    password = password
    workspace = demo
    serverURL = http://localhost:8080

You must already have a valid user and the workspace into which the model will be imported must also already exist.

Then just enter the following command (you have to be in the docdoku-client folder):

    mvn test