Geoportal can be configured to use encrypted passwords for Opensearch/elastic and LDAP server access.

Download the utility from https://github.com/Esri/geoportal-server-catalog/tree/master/geoportal/doc/encrypt_password. This utility can be used to generate encrypted password using AES 256 symmetric encryption algorithm. 

Utility can generate encrypted string in one step for both Opensearch and LDAP server. LDAP server configuration is only needed, if authentication-ldap is used. If any other authentication is used, please generate encrypted password for only opensearch/Elastic.

Please note that if both passwords to be encrypted, it should be generated together. 

* Unzip EncryptPassword.zip in C or D drive.

* Open command prompt

* Make sure that java path is set java --version

* cd c:\EncryptPassword

* Run one command:
```
    EncryptPassword.bat <elastic_pass>  
     OR
   EncryptPassword.bat <elastic_pass> <LDAP serevr pass>
```
Note down Base64 Key, Base64 IV and Encrypted password

**OpenSearch/Elastic configuration**

* Open app-context.xml and use the values noted above
```
 <beans:property name="password" value="" />
 <beans:property name="encryptPassword" value="true" />
 <!-- If encryptPassword =true, Uncomment below and configure the keys -->
 <!-- 
 <beans:property name="base64Key" value="${gpt_base64Key}" />
 <beans:property name="base64Iv" value="${gpt_base64Iv}" />
```
**LDAP configuration**
```
* Add an environment variable ldap_manager_password and set the encrypted password.
   OR
* Open authentication-ldap.xml
* Replace ${ldap_manager_password} with encrypted password
```
