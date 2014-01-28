# Introduction #

Once the prerequisite software have been [installed](Installation-Guide), it's time to deploy this application itself. This part is explained in this page.

##Build
To build the project you need [maven](http://maven.apache.org/).

After installation set the MAVEN_HOME environment variable and then from the docdokuplm root directory:

    mvn install 

##Configuration
The configuration of the application is made by editing the file *ejb-jar.xml*. This file is located inside the docdoku-server-ear.ear under the path "docdoku-server-ejb.jar/META-INF/ejb-jar.xml".

To modify this file, you can either extract the docdoku-server-ear.ear file (with the jar command), make the modifications and then recreate the archive file or perform the modifications directly inside the ear file. A tool like [http://www.7-zip.org 7-zip] on Windows is able to do that.
 
----

###ejb-jar.xml

Here below an extract of the ejb-jar.xml:

    ...
        <session>
            <ejb-name>DataManagerBean</ejb-name>
            <env-entry>
                <env-entry-name>vaultPath</env-entry-name>
                <env-entry-type>java.lang.String</env-entry-type>
                <env-entry-value>/var/lib/docdoku/vault</env-entry-value>
            </env-entry>
        </session>
        <session>
            <ejb-name>IndexSearcherBean</ejb-name>
            <env-entry>
                <env-entry-name>indexPath</env-entry-name>
                <env-entry-type>java.lang.String</env-entry-type>
                <env-entry-value>/var/lib/docdoku/index</env-entry-value>
            </env-entry>
        </session>
        <session>
            <ejb-name>MailerBean</ejb-name>
            <env-entry>
                <env-entry-name>codebase</env-entry-name>
                <env-entry-type>java.lang.String</env-entry-type>
                <env-entry-value>http://docdokuplm.net</env-entry-value>
            </env-entry>
        </session>
        <session>
            <ejb-name>IndexerBean</ejb-name>
            <env-entry>
                <env-entry-name>indexPath</env-entry-name>
                <env-entry-type>java.lang.String</env-entry-type>
                <env-entry-value>/var/lib/docdoku/index</env-entry-value>
            </env-entry>
        </session>
    ...

the parameters to set are:

*vaultPath*: the path where the files will be stored. "/var/lib/docdoku/vault" on the example, could be "C:\docdoku\vault" on Windows.

*indexPath*: the path of the index files, used by the full text engine. "/var/lib/docdoku/index" on the example, could be "C:\docdoku\index" on Windows.

*codebase*: this is the url on which the application is accessible.

----

###pdf converter

The configuration for the pdf converter is located in the property file /com/docdoku/server/viewers/conf.properties :

    com.docdoku.server.viewers.ooHome=/opt/openoffice.org3
    com.docdoku.server.viewers.ooPort=8100

the parameters to set are:

*com.docdoku.server.viewers.ooHome*: the path to the OpenOffice or LibreOffice installation. "/opt/openoffice.org3" on the example, could be "C:\Program Files\OpenOffice.org 3" on Windows.

*com.docdoku.server.viewers.ooPort*: the port on which OpenOffice/LibreOffice will accept requests. "8100", the default port, should be fine.

----

###CAD converter

If you want to setup CAD files converters just follow these [instructions] (Convert-Plugins).

----

###Elastic Search Indexer

If you want to allow document search or product part search you will have to install Elastic Search. Follow these [instructions] (indexing-Plugins).

##Deployment

To deploy the modified docdoku-server-ear.ear, we have to start the glassfish server and log into the admin console (http://localhost:4848/).
Then click on "Applications> Enterprise Applications> Deploy", browse your local drive to select the "docdoku-server-ear.ear" file and upload it to the server.

After that, the application is deployed and you can start using it at http://localhost:8080.