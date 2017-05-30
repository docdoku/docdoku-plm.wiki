## Introduction

Once the prerequisite software have been [installed](Installation-Guide), it's time to deploy this application itself. This part is explained in this page. 

You can either build the EAR from source or you can download it from [DocDokuPLM website](http://www.docdokuplm.com/download/) and jump to the configuration part.

## Build

To build the software you will need few more software.
* [Maven](http://maven.apache.org/) : Don't forget to set the MAVEN_HOME environment variable.
* [NodeJS](http://nodejs.org/download/)

From the docdokuplm root directory:

    mvn install 

### Bower, Grunt-cli

To build the web client you will need this tools. You can install them with: `npm install -g bower grunt-cli`.

_With env-dev maven profile, you will have to start the client yourself. Read [DocDokuPLM web client](Development-Guide#docdokuplm-web-client) for more details._

### pdf converter

The configuration for the pdf converter is located in the property file /com/docdoku/server/viewers/conf.properties:

    com.docdoku.server.viewers.ooHome=/opt/openoffice.org3
    com.docdoku.server.viewers.ooPort=8100

the parameters to set are:

*com.docdoku.server.viewers.ooHome*: the path to the OpenOffice or LibreOffice installation. "/opt/openoffice.org3" on the example, could be "C:\Program Files\OpenOffice.org 3" on Windows.

*com.docdoku.server.viewers.ooPort*: the port on which OpenOffice/LibreOffice will accept requests. "8100", the default port, should be fine.

## Deployment

### using the administrator console

To deploy the modified docdoku-server-ear.ear, we have to start the glassfish server and log into the admin console (http://localhost:4848/).
Then click on "Applications> Enterprise Applications> Deploy", browse your local drive to select the "docdoku-server-ear.ear" file and upload it to the server.
By default, the port is 8080, but you can change it from there: Configurations > server-config > Network Config > Network Listeners > http-listener-1

### from the command line

    {glassfish install dir}/bin/asadmin stop-domain {domainName};   // If not already stopped
    cp {ear dir}/docdoku-server-ear.ear {glassfish install dir}/domains/{domainName}/autodeploy/;
    {glassfish install dir}/bin/asadmin set server.http-service.http-listener.http-listener-1.port={port};
    {glassfish install dir}/bin/asadmin start-domain {domainName};

After that, the application is deployed and you can start using it at http://localhost:{port}.
