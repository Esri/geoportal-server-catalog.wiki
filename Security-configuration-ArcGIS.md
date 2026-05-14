## Configure Geoportal Server to use Portal for ArcGIS authentication

This page describes how to configure Geoportal Server to use ArcGIS Online or Portal for ArcGIS for authentication.

### 1. Add and register geoportal as an application with Portal for ArcGIS/ArcGIS Online
 * For ArcGIS Online, follow the steps [here](https://doc.arcgis.com/en/arcgis-online/manage-data/add-app-url.htm#REG_APP) 
 * For Portal for ArcGIS, follow the steps [here](https://enterprise.arcgis.com/en/portal/latest/use/add-app-url.htm#REG_APP)

### 2. Set argisAuthEnabled to true in app-context.xml to use Portal authentication
```
  <beans:property name="argisAuthEnabled" value="${arcgis_auth_enabled:true}"
```

### 3. Create Portal Groups
Create groups for administrators and publishers in ArcGIS Online/Portal for ArcGIS. Make the right users member of these groups.

### 4. Create Portal Roles
Create a role for administrators and publishers in ArcGIS Online/Portal for ArcGIS. Use the same prefix for the role name (for example 'ROLE_') and follow this by the 2 role names: 'ROLE_ADMIN' and 'ROLE_PUBLISHER'. The suffixes are the same as the roles used in `config.properties` in the `roles` attribute value.

Assign the Portal role to the right users.

When these users sign into Geoportal Server using their ArcGIS Online/Portal account, they will get these roles assigned and Geoportal Server will show the appropriate functionality for the assigned role.

### 5. Update app-context.xml with parameters for Portal for ArcGIS/ArcGIS Online

#### server settings
This section defines the server connection parameters in app-context.xml 
```  
 <!-- ArcGIS Portal Authentication Service, if Portal Authentication is not used, argisAuthEnabled=false. To enable, set argisAuthEnabled=true, configure appId and authorizeURL -->
  <beans:bean id="arcgisAuthService" class="com.esri.geoportal.base.security.ArcgisAuthService">
  	<beans:property name="argisAuthEnabled" value="${arcgis_auth_enabled:true}"/>
    <beans:property name="appId" value="${arcgis_appid:}"/>
    <beans:property name="authorizeUrl" value="${arcgis_authorizeUrl:}"/>
    <beans:property name="createAccountUrl" value="${arcgis_createAccountUrl:}"/>
    <beans:property name="expirationMinutes" value="120" />
    <beans:property name="geoportalAdministratorsGroupId" value="" />
    <beans:property name="geoportalPublishersGroupId" value="" />
    <beans:property name="allUsersCanPublish" value="true" />
    <beans:property name="rolePrefix" value="ROLE_" />
    <beans:property name="showMyProfileLink" value="${arcgis_showMyProfileLink:true}" />
  </beans:bean>
```    
    
Parameter Name | Description
-------------- | ------------
appId | Value is the appID of the geoportal application registered with Portal for ArcGIS or ArcGIS Online
argisAuthEnabled | Default value is "false". Allowed values : "true" or "false"
authorizeUrl | For ArcGIS Online, the value is https://www.arcgis.com/sharing/rest/oauth2/authorize, for Portal for ArcGIS, the value would be something like https://portalServerName/arcgis/sharing/rest/oauth2/authorize.
createAccountUrl | For ArcGIS Online, the value is https://www.arcgis.com/home/createaccount.html,  for Portal for ArcGIS, the value would be something like https://portalServerName/arcgis/home/createaccount.html.
expirationMinutes | Duration for which the authentication will be valid, default is 120 minutes.
geoportalAdministratorsGroupId | Group id in ArcGIS Online or Portal for ArcGIS for Geoportal administrative users.
geoportalPublishersGroupId | Group id in ArcGIS Online or Portal for ArcGIS for Geoportal publishers.
allUsersCanPublish | Whether all users can publish, default is "true".
rolePrefix | Prefix of the role name, default is "ROLE_".
showMyProfileLink | Whether to show the My Profile link in Geoportal, default is "true".


