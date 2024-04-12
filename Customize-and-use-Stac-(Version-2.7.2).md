## Customize and use Stac (Version 2.7.2)

This page contains information about STAC customization and usage.

### Use Stac 

Access the url at http://servername:8080/geoportal/stac, it will 
show the landing page.

### Configure Stac for Stac extension - Transaction (POST and PUT)
```
app-stac.xml

  <beans:bean id="stacController" class="STACService">
	<beans:property name="numFeaturesAddItem" value="500"
	<beans:property name="validateFeature" value="false"
  </beans:bean>
```
Parameter Name | Description
-------------- | ------------
numFeaturesAddItem| Number of features allowed in FeatureCollection in POST request to prevent service timeout.
validateFeature | validate feature in POST and PUT request as per https://github.com/radiantearth/stac-spec/blob/master/item-spec/item-spec.md. default is false

 ### Security in Stac Service
Stac Transaction service is secured similar to Geoportal application
http://servername:8080/geoportal/stac/collections/** are secured by Spring oAuth. 
For simple Authentication, generate token and then append token to request.

```
1. Generate token ->
POST http://localhost:8080/geoportal/oauth/token

username:
password:
client_id:geoportal-client
grant_type:password\

2. Append token
POST http://localhost:8080/geoportal/stac/collections/{collectionID}/items?access_token=token_generated_above
```

