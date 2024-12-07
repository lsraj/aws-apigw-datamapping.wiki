## API types

1) **HTTP API**: Use for lightweight, low-latency APIs when you don’t need the full feature set of REST APIs (for example, simple CRUD APIs for mobile apps or microservices).
2) **WebSocket API**: Use when your application needs real-time, full-duplex communication, like a messaging app or live data updates.
3) **REST API**: Use for feature-rich RESTful APIs that require advanced capabilities like custom authorizers, API keys, request/response transformation, caching, etc.
4) **REST API Private**: Use when you need to create private APIs that should only be accessed from within a VPC or by internal resources, like EC2 instances or Lambda functions inside the VPC.


**Comparison Summary**:

| Feature/Attribute	| HTTP API	| WebSocket API	| REST API (Public)	| REST API (Private)
| ---- | ---- | ---- | ---- | ---- |
| Use Case	| Lightweight APIs, CRUD operations	| Real-time, two-way communication	| Full-featured REST APIs for public-facing services	| Private APIs within a VPC
| Protocol	| HTTP/HTTPS	| WebSocket	| HTTP/HTTPS| 	HTTP/HTTPS |
| Cost	| Lowest	| Higher (due to persistent connections)	| Higher than HTTP API (due to features)	| Similar to public REST API |
| Authentication	| IAM, JWT, Cognito	| IAM, JWT, Cognito	| IAM, API keys, Cognito	| IAM, VPC endpoint, resource policies |
| Integration	| Lambda, HTTP endpoints, AWS services	| Lambda, DynamoDB, SQS, SNS	| Lambda, AWS services, HTTP endpoints	| Lambda, VPC resources (EC2, RDS) |
| Real-time Communication	| No	| Yes	| No	| No |
| API Keys & Usage Plans	| No	| No	| Yes	| Yes |
| Routing	| Basic routing (path and method)	| Connection-based routing	| Advanced routing, method-based	| Advanced routing, method-based |
| Monitoring & Metrics	| Basic (CloudWatch logs)	| Limited	| Full (CloudWatch, API Gateway Metrics)	| Full (CloudWatch, API Gateway Metrics) |
| Security Features	| IAM, Cognito	| IAM, Cognito	| IAM, API keys, WAF, Cognito	| IAM, VPC endpoints, resource policies |


## Service integration:

It is most common to configure the API Gateway to invoke a Lambda function. However, we can often skip this Lambda
function and let the API Gateway communicate directly with the other services. Such service integration significantly
reduces cost and latency.  Our API can then directly connect with the DynamoDB or S3 or invoke a step function
asynchronously. If we use this smartly, it can result in very low latency and cost.


## HTTP integration:

We can configure API Gateway to proxy a request to a third-party HTTP request. Consider, for example, an application
that invokes a third-party API from RapidAPI with the related API keys.

It’s a security risk to embed API keys in the client browser application. It creates messy code if the client has to
invoke several different APIs. Therefore, collating everything into a single API within the API Gateway makes more sense.
Then, based on the path in the API, API Gateway can invoke the related third-party API, with the API key configured in AWS.

All this is possible with HTTP integration.


## Data mapping

Data mapping is handy when we work with service integrations. We can define a schema for transforming the
request and response as it passes through the API Gateway to any AWS service that’s integrated with the API.

Using this mapping as a parameter in the request passed on to the downstream service has much potential.
For example, if we have a service integration where API Gateway is used to trigger an SNS Event, it can be
helpful if we can add the IP address of the caller in the SNS Subject.


## Data model and validation

We can define and enforce a data model for the input request. API Gateway validates this model before actually
passing it into our service. This forms a protective layer, guarding our services against stray invocation attempts.
Any application that’s open to the internet has to worry about security. If it’s a niche application we develop,
we can expect many prying eyes. API Gateway provides several features that can help safeguard the API.

It supports authentication and authorization with API Keys, the Authenticator Lambda function, and Cognito Integration.
It also provides for security in the form of throttling on high loads. We can mask the internal service errors with
clean responses to ensure that the internals remain hidden.


## Usage quotas

We can assign quotas to the individual users by using API keys. For example, we can specify that each API key can
authenticate up to 100 requests per day.


## Deployment stages

API Gateway helps us with non-destructive deployments. We can easily deploy newer versions of the API without
messing with the existing ones. This simplifies the development cycle and enables faster and more frequent deployments.


## Logging and tracing

Because of the integration with CloudWatch and X-Ray services, API Gateway enables an elegant framework for
tracking and debugging individual API requests and responses.

These are just a few major features we get with API Gateway. As we go through each of these in depth, we’ll better
appreciate its power. Let’s get started.
