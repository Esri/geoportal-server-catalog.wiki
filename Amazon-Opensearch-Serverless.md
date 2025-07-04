## Amazon Opensearch Serverless

This page describes how to configure Amazon Opensearch Serverless for Geoportal. Below steps will outline the procedure for configuring Amazon API Gateway, Amazon Lambda and Amazon Opensearch Serverless for Geoportal Catalog UI.

![Geoportal Server on AWS OpenSearch Serverless](https://github.com/user-attachments/assets/b34352f1-a832-496a-873f-fb63f05d252e)

# Create and deploy the Lambda function

To create your function using the Lambda console

1. Navigate to the Lambda console at [https://console.aws.amazon.com/lambda/home](https://console.aws.amazon.com/lambda/home).
   On the left navigation pane, choose **Functions** .
2. Select **Create function** .
3. Configure the following fields:
   * Function
     name: opensearch-function
   * Runtime:
     Python 3.9
   * Architecture:
     x86_64

Keep all other default options and choose **Create function** .

4. Download https://github.com/Esri/geoportal-server-catalog/blob/master/geoportal/doc/aws-serverless/deployment-package.zip

   In the **Code source** section of the function summary page,
   choose the **Upload from** dropdown and select **.zipfile** . Select above downloaded zip and **Save** .
5. The *handler* is the method in your function code that processes events. Under **Runtime settings** , choose **Edit** and change the handler name according to the name of the file in your deployment package where the Lambda function is located. Since your file is   named opensearch-lambda.py, rename the handler to *opensearch-lambda* .lambda_handler.
   For more information, see [Lambda
   function handler in Python](https://docs.aws.amazon.com/lambda/latest/dg/python-handler.html).

Next, you need to configure the permissions in openSearch Serverless’s data access policy to let the Lambda function access the collection.

1. On the Lambda console, navigate to your function.
2. On the Configuration tab, in the Permissions section, under Execution role, copy the value for Role name.

![](assets/20250128_130100_image.png)
3. Add this role name as one of the principals of your collection’s data access policy.
Principals can be [AWS Identity and Access
Management](http://aws.amazon.com/iam) (IAM) users, role ARNs, or SAML identities. These principals must be within the current AWS account.
![](assets/20250128_130528_image.png)
After you add the role name as a principal, you can see the role ARN updated in your rule, as shown in below screenshot.

Now you can grant collection and index permissions to this principal.

For more details about data access policies, refer to [Data access control for Amazon OpenSearch Serverless](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-data-access.html).

Skipping this step or not running it correctly will result in permission errors, and your Lambda code won’t be able to query the Geoportal catalog.

![](assets/20250128_151641_image.png)

**Edit Role of lambda function**

1. On the Lambda console, navigate to your function.
2. On the Configuration tab, in the Permissions section, Click on Execution role
   ![](assets/20250128_131146_image.png)
3. Open Permission Policies![](assets/20250128_131212_image.png)

Add below permission

{
"Sid": "VisualEditor0",
"Effect": "Allow",
"Action": [
"aoss:DashboardsAccessAll",
"aoss:APIAccessAll"
],
"Resource": "*"
}

# Create the API in API Gateway

To create your API using the API Gateway console

1. Navigate to the API Gateway console at [https://console.aws.amazon.com/apigateway/home](https://console.aws.amazon.com/apigateway/home).
   On the left navigation pane, choose APIs.
2. Locate REST API (not private) and choose Build.
3. On the following page, locate the Create new API section and make sure New API is selected.
4. Configure the following fields:
   * API name: opensearch-api
   * Description: Public API for searching an Amazon OpenSearch Service domain
   * Endpoint Type: Regional
5. Choose Create API.
6. Choose Actions and Create Method.
7. Select POST in the dropdown and click the checkmark to confirm.
8. Configure the following settings, then choose Save:

|  Setting                       |  Value              |
| -------------------------------- | --------------------- |
|  Integration type              |  Lambda function    |
|  Use Lambda proxy integration  |  Yes                |
|  Lambda region                 |  *AWS region*       |
|  Lambda function               |  opensearch-lambda  |
|  Use default timeout           |  Yes                |

9. Configure the method request
   Choose Method Request and configure the following settings:

|  Setting            |  Value  |
| --------------------- | --------- |
|  Authorization      |  NONE   |
|  Request Validator  |  None   |
|  API Key Required   |  false  |

Under URL Query String Parameters, choose Add query string and configure the following two parameters:

|  Setting   |  Value      |
| ------------ | ------------- |
|  Name      |  from size  |
|  Required  |  Yes        |

[**Enable CORS**](https://docs.aws.amazon.com/apigateway/latest/developerguide/how-to-cors-console.html) on
the POST resource. Under **Advanced** , set **Access-Control-Allow-Credentials** to 'true'.

# Deploy the API and configure a stage

The API Gateway console lets you deploy an API by creating a deployment and associating it with a new or existing stage.

1. Choose **Actions** and **Deploy API** .
2. For **Deployment stage** choose **New Stage** and name the stage opensearch-api-test.
3. Choose **Deploy.**
4. Configure the following settings in the stage editor, then choose **Save Changes** :

|  **Setting**       |  **Value**  |
| --------------------- | -------------- |
|  Enable throttling  |  Yes         |
|  Rate               |  1000        |
|  Burst              |  500         |

![](assets/20250128_131503_image.png)
Note down the invoke URL and configure this in app-context.xml

<beans:property name=*"awsAPIGatewayEndpoint"* value=*" "* /> <!-- API gateway endpoint -->

# Configure app-context.xml
```
   <beans:property name="engineType" value="opensearch"/> <!-- null | opensearch | elasticsearch -->		
	<beans:property name="awsOpenSearchType" value="serverless "/> <!-- null for all other types of Opensearch | serverless | managed -->
	<!--If awsOpenSearchType = serverless, uncomment and configure awsOpenSearchRegion ( null | valid AWS region),
		awsOpenSearchAccessKeyId, awsOpenSearchSecretAccessKey and awsAPIGatewayEndpoint (API gateway endpoint) 
		https://github.com/Esri/geoportal-server-catalog/tree/master/geoportal/doc/aws-serverless -->
	
	<beans:property name="awsOpenSearchRegion" value="${gpt_awsRegion}"/> 
	<beans:property name="awsOpenSearchAccessKeyId" value="${gpt_awsAccessKeyID}"/>
	<beans:property name="awsOpenSearchSecretAccessKey" value="${gpt_awsSecretAccessKey}"/>
	<beans:property name="awsAPIGatewayEndpoint" value=""/>  	
```