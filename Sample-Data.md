# Loaders #

Once installed, your system may look quite empty. If you can easily add artifacts to the Document Management module, you probably wish to import some models to the Product Structure management tool.

So, we created loader that injects sample data to your freshly installed system.

Firstly, you need to configure it. To do so, edit the file docdoku-client/src/test/resources/com/docdoku/loaders/config.properties:

    login = florent
    password = password
    workspace = demo
    serverURL = http://localhost:8080

You must already have a valid user and the workspace into which the model will be imported must also already exist.

Then just enter the following command (you have to be in the docdoku-client folder and [maven](http://maven.apache.org/) should have been installed before):

    mvn test

That's it! (Don't forget to check the parts on the left side to display the model)