
**What's integration?**

Modern distributed systems span multiple components, which may communicate with each other.
Integration is the term used for a collection of tools and techniques for connecting such systems.
The data format expected by the API may differ from the format the caller expects. To address this,
API Gateway provides a strong framework for data mapping to bridge such mismatch..

API Gateway provides a strong framework for bridging such a mismatch. API Gateway provides several different types of integration with services in and outside of AWS. This chapter covers the data mapping required for such integration.

**Types of integration**

When we define request integration with API Gateway, we have only three logical options.

 * We can integrate with an API inside AWS.
 * We can integrate with an API outside of AWS.
 * We can process the request within the API Gateway.

Most of AWS is a collection of REST APIs. All the services export a REST API that allows the client to
connect with it and submit a payload for processing. The API Gateway can expose such an API to the
external world, along with the appropriate protection.

The API Gateway also works as a proxy for external APIs, using an HTTP integration, and it can
process the API within itself by using a mock integration.


## Request Integration

The API Gateway has several different ways of constructing the payload when it invokes the remote API.
It can build the target API call's body, headers, path, and query parameters based on the input request's
body, headers, path parameters, and query parameters. This process is called request integration.
AWS gives us a set of powerful tools that can implement this integration with very low latency and cost.

### Integration within AWS

AWS uses IAM roles for this purpose. When integrating an AWS service with the API Gateway, we must
specify an IAM role that the API Gateway can assume while invoking the service. AWS internally manages
the exchange of tokens and headers for all the authentication and authorization required under the hood.


## Query Parameters

Consider the URL, https://example.com?arg1=val1&arg2=val2. Here, arg1 and arg2 are called query parameters.
We need query parameter integration in two scenarios.
 * The URL invoking our API contains query parameters that should pass into the target API.
 * The URL of the target API requires some query parameters.

API Gateway enables either of them. When we integrate the requests, we can change the query parameters to
get the required mapping.
