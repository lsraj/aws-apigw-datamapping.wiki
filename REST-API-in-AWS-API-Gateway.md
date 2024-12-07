# REST API in AWS API Gateway

Any REST API definition has three components:
1) URL
2) HTTP method
3) Definition for request/response payloads.


## Resources and methods

Any API in the API Gateway can have several resources, and each resource can have several methods.
Finally, each resource with a method has a unique integration on the API Gateway.

Now, what does that mean? The API has one base URL for invoking an API, but there are several
endpoints in there. AN example Hello World API endpoint looks like ```https://{baseurl}/hello```.

Here, ```hello``` is the resource. We can have several endpoints in the same API. For example,
with ```https://{baseurl}, https://{baseurl}/res1, https://{baseurl}/res1/res2```, and so on.
Each endpoint can provide different HTTP methods (```GET, POST, PUT, DELETE, PATCH, and OPTIONS```).
Thus, we can have six ways to invoke the ```https://{baseurl}/hello``` endpoint.


## Integration:

API Gateway provides five ways of integrating the request. These are:
 - Lambda function,
 - an HTTP integration,
 - Mock integration
 - AWS Service
 - VPC link

In simple words, this part of the API defines what an incoming API request means for us.
We can also tweak the incoming data and alter its values or headers.

REST API can be configured on the method request. Here, we can add special functionality
like payload validation, authorization, header validation, and so on.

Just like an integration request maps the incoming request to something in the cloud, the integration
response maps and translates the API’s response.

Finally, a method response validates and fixes the API’s response.


## Stage and deployment

AWS doesn’t directly deploy the API as we fill in these details. After we make all the required changes
to the API, we have to explicitly deploy the API to the required stage. This is useful for managing the
test and production environments, or for managing API versions.

Deployment remains unchanged while we can make more changes and deploy it to stage v2. This makes it
very easy to make blue-green deployments with API Gateway.

