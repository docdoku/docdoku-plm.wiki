# Loaders #

Once installed, your system may look quite empty. If you can easily add artifacts to the Document Management module, you probably wish to import some models to the Product Structure management tool.

So, we created loader that injects sample data to your freshly installed system.

To use it you have to compiled the application using [maven](http://maven.apache.org/). For that you need the source code, you may download it as a zip file or of course using git command. Then in the root folder just enter:

    mvn install

After that, go into the "docdoku-client" folder and launch either "loadSample.sh" or "loadSample.bat" depending on your OS and answer the questions.

That's it, don't forget to check the checkboxes in front of the parts on the left side to display the model!