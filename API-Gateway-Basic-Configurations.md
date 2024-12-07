
## Data Mapping


**Data flow**

When REST API is invoked, the data flows through a series of steps:

1) The method request identifies the incoming request and extracts components like the path parameters, headers, and query parameters. It can validate the request based on these components.

2) The integration request maps the available inputs to the inputs required by the target API. It has the required IAM role needed to invoke the target API.

3) The target API could be a Lambda function, any AWS service, or an external URL our API invokes as part of the integration.

4) The integration response maps the response from the target service to the response expected by the API client.

5) The method response patches up the response so that it’s ready to return. This step can alter headers or the response status code based on the configuration.

Data mapping in the API Gateway is a powerful tool. A few lines of code here can significantly reduce the cost and
latency of our APIs. In addition, data mapping is essential for AWS service integration.

**Apache Velocity**

We can have a complex data transformation at the API Gateway, not just mapping fields. We can modify the fields
and parse or convert them per the business requirement.

Apache Velocity defines a standard language for such data mapping and transformation. API Gateway adopts this
as a standard for mapping the request and response of the API.
require a detailed tutorial.



## API Authentication and Authorization

Authentication involves ensuring that the API client is indeed what it claims to be.

authorization ensures that the client should be allowed to do what they’re trying to do.

Both are equally important when we work with API gateway. First, we must ensure that the client
is genuine. The task doesn’t end there. We should also ensure that the client is authorized to do
what they’re trying to do.

Authentication is implemented using login credentials, JWT tokens, or keys that define an understanding
between the client and server.

Authorization is implemented within AWS based on the IAM role assigned to the request.

Method requests take care of the security of the API Gateway. This step has features to validate
the HTTP headers and the body. It can connect with services like AWS Cognito and AWS Lambda for
elaborate validation.

Additionally, we can use the AWS Web Application Firewall (WAF) to filter out unwanted requests.
A firewall is very useful for blocking unwanted requests. Typical legacy firewalls enable IP and
port blocking. WAF is a smart firewall capable of handling a lot more than that. It can identify
shady requests that can compromise security and can block them before they can damage our application.

Within the API Gateway, security is managed by the Lambda authorizers in the method request step.
AWS Cognito can provide us with this functionality out of the box.


## API Throttling

**Why throttle?**

Anything in excess is wrong. When the traffic bursts beyond limits, it could overburden the system.
The traffic surge could also be caused by a hacker, not actual good traffic. When hackers try to attack
the application by simultaneously making too many API calls, it shows up as a DDoS attack on the
API Gateway. AWS has several services dedicated to security against such attacks. The AWS Shield is the
most popular for guarding against DDoS attacks.`

The simplest way to hold back such attacks is through throttling. We can restrict the burst of
API invocations with this configuration. Throttling limits the number of concurrent API invocations to
ensure that our system isn’t surprised by more requests than it can handle.

**Request rate and burst**


API Gateway allows us to define throttling in two components:
 - the number of requests per second. The rate determines the maximum aggregate rate over the second.
 - the burst count. burst defines the maximum number of concurrent requests.

These limits are applied at deployment stage.


## API Keys


Authentication and authorization some times is too excessive. At times, a complex password is enough to take
us through in cases where risk doesn’t justify the overheads of other forms of security.

An API key is a complex string we can use to identify a client making the API call. API Gateway expects this
key in a request header, x-api-key. Based on this key, the API Gateway can handle authentication and
authorization for the request.

API Gateway has a pool of such keys along with the access and quota allocated to each key. It tracks all the
invocations using a particular API key and uses this detail to authorize any new invocation.

Note that the API keys are specific to the account and region, not restricted by any particular API. So, several
APIs in an account and region can share the same API key.


## API Logging

CloudWatch


## API Tracing

Amazon X-Ray helps us see through the complete stack and look for what we need to know. In microservice and
serverless architecture, tracking how different services process a particular request is challenging.
AWS X-Ray makes this possible. It helps us trace a single request as it passes through different services
and components of the system.

It can trace through the path taken by every API request and comes up with a wonderful visualization of how
that request was processed at each service.


## API Logging Deep Dive



## API Caching


## CORS
