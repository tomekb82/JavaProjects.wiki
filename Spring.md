**Create custom project: http://start.spring.io/**

# Asynchronous methods
**repo: JavaProjects/Spring/net_official_tutorial/gs-async-method**

One approach to scaling services is to run expensive jobs in the background and wait for the results using Java’s Future interface. Java’s Future is essentially a container housed to hold the potential results. It gives you methods to let you poll if the results have arrived yet, and when they have, the ability to access the results.

The FacebookLookupService class uses Spring’s RestTemplate to invoke a remote REST point (graph.facebook.com), and then convert the answer into a Page object.

The class is marked with the @Service annotation, making it a candidate for Spring’s component scanning to detect it and add it to the application context.

The findPage method is flagged with Spring’s @Async annotation, indicating it will run on a separate thread. The method’s return type is Future<Page> instead of Page, a requirement for any asynchronous service. This code uses the concrete implementation of AsyncResult to wrap the results of the Facebook query.

# Spring boot
**repo: JavaProjects/Spring/net_official_tutorial/spring_boot**

# RESTful Web Service with jQuery/AngularJS
**repo: JavaProjects/Spring/net_official_tutorial/gs-consuming-rest-jquery**

**repo: JavaProjects/Spring/net_official_tutorial/gs-consuming-rest-angularjs**

# CORS
**repo: JavaProjects/Spring/net_official_tutorial/gs-rest-service-cors**

 jQuery client that consumes a Spring MVC-based RESTful web service.

RESTful web service with Spring that includes headers for Cross-Origin Resource Sharing (CORS) in the response.

Filter requests for CORS
So that the RESTful web service will include CORS access control headers in its response, you’ll need to write a filter that adds those headers to the response.This SimpleCORSFilter class provides a simple implementation of such a filter.SimpleCORSFilter responds to all requests with certain Access-Control-* headers. In this case, the headers are set to allow POST, GET, OPTIONS, or DELETE requests from clients originated from any host. 

# SOAP web service
**repo:JavaProjects/Spring/net_official_tutorial/SOAP_web_service**

The project you create needs to include spring-ws-core as a dependency in your build file as well as wsdl4j.

**Create an XML schema to define the domain:**
The web service domain is defined in an XML schema file (XSD) that Spring-WS will export automatically as a WSDL.
Create an XSD file with operations to return a country’s name, population, capital and currency

**Generate domain classes based on an XML schema:**
The next step is to generate Java classes from the XSD file. The right approach is do this automatically during build time using a maven plugin.

**Create country repository: **
In order to provide data to the web service, create a country repository. In this guide you create a dummy country repository implementation with hardcoded data.

**Create country service endpoint:**
To create a service endpoint, you only need a POJO with a few Spring WS annotations to handle the incoming SOAP requests.

@Endpoint registers the class with Spring WS as a potential candidate for processing incoming SOAP messages.

@PayloadRoot is then used by Spring WS to pick the handler method based on the message’s namespace and localPart. (@PayloadRoot(namespace = NAMESPACE_URI, localPart = "getCountryRequest"))

@RequestPayload indicates that the incoming message will be mapped to the method’s request parameter.

The @ResponsePayload annotation makes Spring WS map the returned value to the response payload.

**Configure web service beans:** Create a new class with Spring WS related beans configuration

- Spring WS uses a different servlet type for handling SOAP messages: MessageDispatcherServlet. It is important to inject and set ApplicationContext to MessageDispatcherServlet. Without that, Spring WS will not detect Spring beans automatically.

- DefaultMethodEndpointAdapter configures annotation driven Spring WS programming model. This makes it possible to use the various annotations like @Endpoint mentioned earlier.

- DefaultWsdl11Definition exposes a standard WSDL 1.1 using XsdSchema

**Testing:**

1)Create a file request.xml containing the following SOAP request:

2)SOAP UI

3) $ curl --header "content-type: text/xml" -d @request.xml http://localhost:8080/ws

# JPA Data

**repo: JavaProjects/Spring/net_official_tutorial/JPA**

**Define a simple entity:** In this example, you store Customer objects, annotated as a JPA entity(@Entity).

**Create simple queries: **create a repository interface that works with Customer entities, 

CustomerRepository extends the CrudRepository interface. The type of entity and ID that it works with,Customer and Long, are specified in the generic parameters on CrudRepository. By extending CrudRepository, CustomerRepository inherits several methods for working with Customer persistence, including methods for saving, deleting, and finding Customer entities.

    ConfigurableApplicationContext context = SpringApplication.run(Application.class);
    CustomerRepository repository = context.getBean(CustomerRepository.class);
    // save a couple of customers
    repository.save(new Customer("Jack", "Bauer"));
    // fetch all customers
    Iterable<Customer> customers = repository.findAll();
    // fetch an individual customer by ID
    Customer customer = repository.findOne(1L);
    context.close();

**Restowe API:** testy przez curl (patrz repo: JPA/gs-accessing-data-rest)

# Web Sockets
**repo: JavaProjects/Spring/net_official_tutorial/WebSocket/gs-messaging-stomp-websocket**

hello world" application that sends messages back and forth, between a browser and the server. WebSocket is a very thin, lightweight layer above TCP. It makes it very suitable to use "subprotocols" to embed messages. STOMP messaging with Spring to create an interactive web application.
