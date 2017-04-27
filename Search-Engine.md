DocDokuPLM Indexer use the ElasticSearch Java API. To search file or part, you’ll have to use ElasticSearch.

## Download and Install

Elasticsearch can be downloaded directly from their [site](https://www.elastic.co/downloads/past-releases/) in zip, tar.gz, deb, or rpm packages. Choose the 1.7.x version.
You can extract the archive file in a repertory and start using ElasticSearch.
For linux plateform, prefer DEB packages or RPM packages. This includes installing an init script at /etc/init.d/elasticsearch which starts Elasticsearch on boot. 

## Launch

If you install ElasticSearch with DEB or RPM use $`sudo service elasticsearch start` and $`sudo service elasticsearch stop` to launch and stop elasticsearch. ( You can automate the elasticsearch launch on debian OS with $`sudo update-rc.d elasticsearch defaults`. )

Else you can run $`ELASTICSEARCH_HOME/bin/elasticsearch`.

## Dynamic Scripting

**Only for DocdokuPLM version 2.0**

The indexing facility require the dynamic scripting enabled on elasticsearch.
To enable this functionnality, in elasticsearch change the elasticsearch configuration file and add this line:

     script.inline: on  //for elasticsearch 2.*

or 

     script.disable_dynamic: false  //for elasticsearch 1.4+


