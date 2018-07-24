## Introduction

Once the prerequisite software have been [installed](Installation-Guide), it's time to deploy this application itself. This part is explained in this page. 

You can either build the EAR from source or you can download it from [DocDokuPLM website](http://www.docdokuplm.com/development-zone/) and jump to the configuration part.

## Build

To build the software you will need few more software.
* [Maven](http://maven.apache.org/) : Don't forget to set the MAVEN_HOME environment variable.
* [NodeJS](http://nodejs.org/download/) (8+ LTS)
* npm (latest)

### DocDokuPLM 2.0

From the `docdoku-plm` root directory:

    mvn install 

### DocDokuPLM 2.5

EPLMP must be built before docdokuplm for version 2.5


    git clone https://github.com/polarsys/eplmp.git
    cd eplmp
    mvn clean install


The ear is located in `eplmp-server/eplmp-server-ear/target/`

Then, from the docdokuplm root directory:

    mvn install 


## Deployment

### DocDokuPLM 2.0

[Glassfish 4](https://javaee.github.io/glassfish/).

#### using the administrator console

To deploy the modified docdoku-server-ear.ear, we have to start the glassfish server and log into the admin console (http://localhost:4848/).
Then click on "Applications> Enterprise Applications> Deploy", browse your local drive to select the "docdoku-server-ear.ear" file and upload it to the server.
By default, the port is 8080, but you can change it from there: Configurations > server-config > Network Config > Network Listeners > http-listener-1

#### From the command line

    {glassfish install dir}/bin/asadmin stop-domain {domainName};// If not already stopped
    cp {ear dir}/docdoku-server-ear.ear {glassfish install dir}/domains/{domainName}/autodeploy/;
    {glassfish install dir}/bin/asadmin set server.http-service.http-listener.http-listener-1.port={port};
    {glassfish install dir}/bin/asadmin start-domain {domainName};

After that, the application is deployed and you can start using it at http://localhost:{port}.

### DocDokuPLM 2.5

[fish.payara.distributions:payara:4.1.2.181](http://search.maven.org/remotecontent?filepath=fish/payara/distributions/payara/4.1.2.181/payara-4.1.2.181.zip)

#### using the administrator console

To deploy the modified eplmp-server-ear.ear, we have to start the glassfish server and log into the admin console (http://localhost:4848/).
Then click on "Applications> Enterprise Applications> Deploy", browse your local drive to select the "eplmp-server-ear.ear" file and upload it to the server.
By default, the port is 8080, but you can change it from there: Configurations > server-config > Network Config > Network Listeners > http-listener-1

#### From the command line

    {glassfish install dir}/bin/asadmin stop-domain {domainName};// If not already stopped
    cp {ear dir}/eplmp-server-ear.ear {glassfish install dir}/domains/{domainName}/autodeploy/;
    {glassfish install dir}/bin/asadmin set server.http-service.http-listener.http-listener-1.port={port};
    {glassfish install dir}/bin/asadmin start-domain {domainName};

#### Plugins

You can deploy some plugins in DocDokuPLM 2.5. Copy them to the autodeploy folder, or with asadmin command.

Plugins available:

* docdoku-plm/converter-all/converter-all-ear/target/converter-all-ear-2.5-SNAPSHOT.ear
* docdoku-plm/converter-dae/converter-dae-ear/target/converter-dae-ear-2.5-SNAPSHOT.ear
* docdoku-plm/converter-ifc/converter-ifc-ear/target/converter-ifc-ear-2.5-SNAPSHOT.ear
* docdoku-plm/converter-obj/converter-obj-ear/target/converter-obj-ear-2.5-SNAPSHOT.ear
* docdoku-plm/converter-step/converter-step-ear/target/converter-step-ear-2.5-SNAPSHOT.ear
* docdoku-plm/importer-attributes/importer-attributes-ear/target/importer-attributes-ear-2.5-SNAPSHOT.ear
