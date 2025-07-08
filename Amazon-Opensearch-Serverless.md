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

# Create ALB and set above lambda function as target
https://docs.aws.amazon.com/elasticloadbalancing/latest/application/create-application-load-balancer.html
https://docs.aws.amazon.com/elasticloadbalancing/latest/application/lambda-functions.html

Note down the ALB URL and configure this in app-context.xml
<beans:property name=*"awsALBEndpoint"* value=*" "* /> 

