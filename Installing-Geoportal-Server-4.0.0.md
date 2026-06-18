# Install Prerequisites

- Install Java
  
  - Geoportal was tested with JDK 25. There are several providers of JDK, including but not limited to [AdoptOpenJDK](https://adoptium.net/download?link=https%3A%2F%2Fgithub.com%2Fadoptium%2Ftemurin25-binaries%2Freleases%2Fdownload%2Fjdk-25.0.3%252B9%2FOpenJDK25U-jdk_x64_windows_hotspot_25.0.3_9.msi&vendor=Adoptium).
- Install Elasticsearch (8.x) or OpenSearch 3.5 or higher. We have also been running on [Elastic on Microsoft Azure](https://www.elastic.co/virtual-events/getting-started-elastic-microsoft-azure) and [AWS OpenSearch](https://www.elastic.co/virtual-events/getting-started-elastic-microsoft-azure) (Managed and Serverless)
  
  - Elasticsearch:
    - Download link: https://www.elastic.co/downloads/elasticsearch
    - Geoportal was tested with Elasticsearch version 8.8.2
  - OpenSearch:
    - Download link: https://artifacts.opensearch.org/releases/bundle/opensearch/3.6.0/opensearch-3.6.0-windows-x64.zip
    - Geoportal was tested with OpenSearch version 3.5
- Install Tomcat 11.x
  
  - Download link: https://dlcdn.apache.org/tomcat/tomcat-11/v11.0.22/bin/apache-tomcat-11.0.22.exe
  - Installation guide: https://tomcat.apache.org/tomcat-11.0-doc/setup.html
  - Geoportal was tested with Tomcat 11.0.10

Even though we have built and tested Geoportal Server with the system environment above, it should work with many other similar environments as well. Please note that Internet Explorer 11 is no longer supported, please use newer versions or a different browser.

# Deploy Geoportal Server

- Deploy geoportal.war to Tomcat (e.g. by copying geoportal.war file to the webapps folder).
- Quick updates of configuration
  
  - It is noticed that in some cases you need to update the nodes in app-context.xml in geoportal\WEB-INF\classes\config to the machine name to connect to Elasticsearch, e.g.
  
  ```
  <beans:property name="nodes">
    		<beans:list>
    			<beans:value>gptsrv12r2</beans:value>
    		</beans:list>
    	</beans:property>
  ```
- Update your Geoportal essential configuration
  
  - [Main configuration file](#main-configuration-file)
  - [Security](#security-configuration)
  - [Logging](#logging)
- Restart Tomcat
- Run quick smoke test
  
  - Open geoportal web page (e.g. http://localhost:8080/geoportal)
  - Signin as gptadmin/gptadmin (top right)
  - Upload a few metadata records (top right)
  - Perform search (left panel), if search return the matching records, then the basic installation is working
- Perform additional configuration as necessary

# Configure Geoportal Server

## Main configuration file

The main configuration file for setting the cluster and node name(s) for Elasticsearch cluster is webapps/geoportal/WEB-INF/classes/config/app-context.xml. By default, Geoportal is configured to look on the localhost for a cluster named elasticsearch. If you need to change any of the Elasticsearch or OpenSearch related configuration, please see [Search Engine configuration](Search-engine-configuration) and [Index configuration](Index-configuration.md).

## Security configuration

You can configure various authentication options such as simple, LDAP, OAuth2 in Geoportal. The main configuration file for security is  webapps/geoportal/WEB-INF/classes/config/config.properties and app-context.xml. [Security Configuration detail](Security-configuration-4.x)

* To configure geoportal to use simple authentication, see - [Security Configuration Simple](Security-configuration-Simple-4.x)
* To configure geoportal to use LDAP authentication, see [Security configuration LDAP](Security-configuration-LDAP-4.x)
* To configure geoportal to use ArcGIS authentication, see [Security configuration ArcGIS](Security-configuration-ArcGIS-4.x)

## Logging

webapps/geoportal/WEB-INF/classes/log4j.properties
Logging properties. You can modify the location of the log file by updating:
log4j.appender.file.File

Elasticsearch mappings for the "metadata" index
webapps/geoportal/WEB-INF/classes/config/elastic-mappings-7.json
Contains the Elasticsearch mappings for the "metadata" index, used
when Geoportal auto-creates the "metadata" index.
Whenever you create a "metadata" index within Elasticsearch, you'll
need to include these mappings within your request "PUT" request.

## Make additional metadata elements discoverable

Click [here](https://github.com/Esri/geoportal-server-catalog/wiki/Mapping-XML-element-to-Elasticsearch-field) for details.

## Customize search panel

Click [here](https://github.com/Esri/geoportal-server-catalog/wiki/Customize-search-panel) for details.

## Add support for another language in the interface

Click [here](https://github.com/Esri/geoportal-server-catalog/wiki/Localization) for details.

**Note:**
There are many other configuration options in Geoportal Server, please visit the [Configuration and Customization](https://github.com/Esri/geoportal-server-catalog/wiki) section of wiki home for more details.

