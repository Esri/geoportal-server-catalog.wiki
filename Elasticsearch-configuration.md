## Configure Geoportal Server to use Elasticsearch

This page describes ElasticSearch related configuration within Geoportal Server.

### Elasticsearch related parameters within Geoportal

This section describes Elasticsearch related parameters within geoportal, the parameters are located in [Tomcat9]/webapps/geoportal/WEB-INF/classes/config/app-context.xml


```
         <beans:bean id="elasticContext" class="com.esri.geoportal.lib.elastic.ElasticContextHttp">
		<beans:property name="clusterName" value="${es_cluster:elasticsearch}" />
		<beans:property name="indexName" value="${gpt_indexName:metadata}" />
		<beans:property name="collectionIndexName" value="${gpt_collectionIndexName:collections}" />
		<beans:property name="indexNameIsAlias" value="true" />
		<beans:property name="autoCreateIndex" value="true" />
		<beans:property name="allowFileId" value="false" />
		<beans:property name="mappingsFile" value="${gpt_mappingsFile:config/elastic-mappings.json}" />
		<beans:property name="mappingsFile7" value="${gpt_mappingsFile:config/elastic-mappings-7.json}" />
		<beans:property name="httpPort" value="9200" />		
		<beans:property name="proxyBufferSize" value="8192" />
		
		<!-- Uncomment and complete the following if you want to use secured Elastic -->
		<!--
		<beans:property name="useHttps" value="true" />
		<beans:property name="username" value="" />
		<beans:property name="password" value="" />	-->	
 
		<beans:property name="nodes">
			<!-- The list of host names within the Elasticsearch cluster, one value element per host -->
			<beans:list>
				<beans:value>${es_node:localhost}</beans:value>
			</beans:list>
		</beans:property>
	</beans:bean>
```

Parameter Name | Description
-------------- | ------------
clusterName | The name of the cluster, default value is "elasticsearch", you can specify the name here directly, or you can have a system property named "es_cluster" that define the cluster name.
indexName | The name of the index in Elasticsearch.
collectionIndexName | The name of the Stac Collection index in Elasticsearch.
indexNameIsAlias | If indexName is an alias for the index name. When Geoportal starts for the first time, it will create an Elasticsearch index named "metadata_v1" and aliased as "metadata" by default. If you create a new index in Elasticsearch, just need to change the alias to point to the new index in Elasticsearch.
autoCreateIndex | If set to "true", index will be created when Geoportal starts.
allowFileId | If set to "true", you can use the metadata file id as Elasticsearch id, the id will not be used if the id contains forward slash (e.g. in urls).
mappingsFile | The location of Geoportal mapping defines Elasticsearch mappings.
nodes |this contain the nodes for Elasticsearch cluster, default is localhost. It can be configured as a system property similar to clusterName above.

### Configure Geoportal to use Elasticsearch with multiple nodes 
If you have a cluster with multiple nodes, you can define it in one of two ways:

 * Add the following to [Tomcat8]/conf/catalina.properties, es_node is a comma separated list.
   
```
#Geoportal
es_cluster=myclustername
es_node=host1,host2
```

 * OR, update app-context.xml
   
```
  <beans:bean id="elasticContext" class="com.esri.geoportal.db.elastic.ElasticContext">
    <beans:property name="clusterName" value="myclustername" />
    <beans:property name="nodes">
        <beans:value>host1</beans:value>
        <beans:value>host2</beans:value>
      </beans:list>
    </beans:property>
  </beans:bean>  
```
### Disable SSL in  Elasticsearch

   Elastic 8.x is by default SSL enabled. To disable SSL in Elastic 8.x, please follow below steps:
 * Local Elasticsearch
```
Open <elastic_root>\config\elasticsearch.yml and find the following lines. change 'true' to false

xpack.security.transport.ssl.enabled: true
xpack.security.http.ssl.enabled: true

Save the file and restart elasticsearch
```
### Configure Geoportal to use local secured Elasticsearch 
```
Open app-context.xml

<beans:property name="httpPort" value="9200" />
<beans:property name="username" value="elastic username" />
<beans:property name="password" value="elastic password" />
<beans:property name="useHttps" value="true" />

```

### Configure Geoportal to use elastic back-end from AWS OpenSearch

It is possible to use Geoportal Server with the AWS OpenSearch PAAS elastic service. This opens the possibility to scale your catalog while also minimizing the maintenance you need to do yourself of the elastic cluster.

To configure Geoportal Server for use of AWS-based elastic you only need to get the configuration right. In `app-config.xml` set:

```
<beans:property name="httpPort" value="443" />
<beans:property name="username" value="your AWS username for elastic" />
<beans:property name="password" value="your AWS password for elastic" />
<beans:property name="useHttps" value="true" />
...
<beans:property name="nodes">
  <!-- The list of host names within the Elasticsearch cluster, one value element per host -->
  <beans:list>
    <beans:value>[the open search uri, something like abcdefg-123456.us-west-1.es.amazonaws.com]</beans:value>
  </beans:list>
</beans:property>

```
### Configure Elasticsearch for aggregate on built in field(_id) 
This step is only applicable for Elastic 8.x

* Local Elasticsearch
```
Open <elastic_root>\config\elasticsearch.yml and add below line

indices.id_field_data.enabled: true

Save the file and restart Elastic
```

* AWS/AZURE Elastic
```
curl --location --request PUT 'https://4029b37006864504959ec7f6185662ad.westeurope.azure.elastic-cloud.com/_cluster/settings' \
--header 'Content-Type: application/json' \
--header 'Authorization: Basic ...' \
--data '{
    "persistent" : {
        "indices.id_field_data.enabled" : true
    }
}'
```


