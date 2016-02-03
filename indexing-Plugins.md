DocDokuPLM Indexer use the ElasticSearch Java API. To search file or part, you’ll have to use ElasticSearch.

## Downlad and Install

Elasticsearch can be downloaded directly from their [site](http://www.elasticsearch.org/download/) in zip, tar.gz, deb, or rpm packages.
You can extract the archive file in a repertory and start using ElasticSearch.
For linux plateform, prefer DEB packages or RPM packages. This includes installing an init script at /etc/init.d/elasticsearch which starts Elasticsearch on boot. 

## Launch

If you install ElasticSearch with DEB or RPM use $`sudo service elasticsearch start` and $`sudo service elasticsearch stop` to launch and stop elasticsearch. ( You can automate the elasticsearch launch on debian OS with $`sudo update-rc.d elasticsearch defaults`. )

Else you can run $`ELASTICSEARCH_HOME/bin/elasticsearch`.

## Configuration

If you modify the host or the ports of elasticsearch change the config file in : DOCDOKUPLM_HOME/docdoku-server/docdoku-server-ejb/src/main/ressources/com/docdoku/server/esindexer/conf.properties.

If you plan to use a different cluster, change the elasticsearch configuration file, and modify the cluster name :
  
    cluster.name: myclustername

Then update the conf.properties file and report the cluster name

    cluster.name=myclustername

## Dynamic Scripting
The indexing facility require the dynamic scripting enabled on elasticsearch.
To enable this functionnality, in elasticsearch change the elasticsearch configuration file and add this line:

     script.inline: on  //for elasticsearch 2.*

or 

     script.disable_dynamic: false  //for elasticsearch 1.4+


