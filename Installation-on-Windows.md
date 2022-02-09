### First Step: 
- Download and install the `.zip` package listed [here](https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.17.0-windows-x86_64.zip)
- Unzip it with your favourite unzip tool. This will create a folder called elasticsearch-7.17.0, which we will refer to as %ES_HOME%. In a terminal window, cd to the %ES_HOME% directory, for instance:

    `# cd c:\elasticsearch-7.17.0`


### Second Step: 
- Enable automatic creation of system indices
- Some commercial features automatically create indices within Elasticsearch. By default, Elasticsearch is configured to allow automatic index creation, and no additional steps are required. However, if you have disabled automatic index creation in Elasticsearch, you must configure action.auto_create_index in elasticsearch.yml to allow the commercial features to create the following indices:

    `# action.auto_create_index: .monitoring*,.watches,.triggered_watches,.watcher-history*,.ml*`


### Third Step: 
- Running elasticsearch from cmd with the following command

    `# .\bin\elasticsearch.bat`

- By default Elasticsearch prints its logs to the console (`STDOUT`) and to the `<cluster name>.log` file within the logs directory. Elasticsearch logs some information while it is starting up, but once it has finished initializing it will continue to run in the foreground and won’t log anything further until something happens that is worth recording. While Elasticsearch is running you can interact with it through its HTTP interface which is on port 9200 by default. To stop Elasticsearch, press `Ctrl-C`.


### Fourth Step: 
- Configuring Elasticsearch on the command line
- Elasticsearch loads its configuration from the `%ES_HOME%\config\elasticsearch.yml` file by default.
- Any settings that can be specified in the config file can also be specified on the command line, using the `-E` syntax as follows:

    `# .\bin\elasticsearch.bat -Ecluster.name=my_cluster -Enode.name=node_1`


### Fifth Step: 
- Check that Elasticsearch is running
- You can test that your Elasticsearch node is running by sending an HTTP request to port `9200` on `localhost:`

    `# GET /`

which should give you a response something like this:

    {
      "name" : "Cp8oag6",
      "cluster_name" : "elasticsearch",
      "cluster_uuid" : "AT69_T_DTp-1qgIJlatQqA",
      "version" : {
        "number" : "7.17.0",
        "build_flavor" : "default",
        "build_type" : "tar",
        "build_hash" : "f27399d",
        "build_date" : "2016-03-30T09:51:41.449Z",
        "build_snapshot" : false,
        "lucene_version" : "8.11.1",
        "minimum_wire_compatibility_version" : "1.2.3",
        "minimum_index_compatibility_version" : "1.2.3"
      },
      "tagline" : "You Know, for Search"
    }

### Sixth Step: 
