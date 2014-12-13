# Asynchronous methods
**repo: JavaProjects/Spring/net_official_tutorial/gs-async-method**

One approach to scaling services is to run expensive jobs in the background and wait for the results using Java’s Future interface. Java’s Future is essentially a container housed to hold the potential results. It gives you methods to let you poll if the results have arrived yet, and when they have, the ability to access the results.

The FacebookLookupService class uses Spring’s RestTemplate to invoke a remote REST point (graph.facebook.com), and then convert the answer into a Page object.

The class is marked with the @Service annotation, making it a candidate for Spring’s component scanning to detect it and add it to the application context.

The findPage method is flagged with Spring’s @Async annotation, indicating it will run on a separate thread. The method’s return type is Future<Page> instead of Page, a requirement for any asynchronous service. This code uses the concrete implementation of AsyncResult to wrap the results of the Facebook query.

# Spring boot
**repo: JavaProjects/Spring/net_official_tutorial/spring_boot**

# RESTful Web Service with jQuery
**repo: JavaProjects/Spring/net_official_tutorial/gs-consuming-rest-jquery**

# CORS
**repo: JavaProjects/Spring/net_official_tutorial/gs-rest-service-cors**

 jQuery client that consumes a Spring MVC-based RESTful web service.

RESTful web service with Spring that includes headers for Cross-Origin Resource Sharing (CORS) in the response.

Filter requests for CORS
So that the RESTful web service will include CORS access control headers in its response, you’ll need to write a filter that adds those headers to the response.This SimpleCORSFilter class provides a simple implementation of such a filter.SimpleCORSFilter responds to all requests with certain Access-Control-* headers. In this case, the headers are set to allow POST, GET, OPTIONS, or DELETE requests from clients originated from any host. 
