# Asynchronous methods
**repo: JavaProjects/Spring/net_official_tutorial/gs-async-method**

One approach to scaling services is to run expensive jobs in the background and wait for the results using Java’s Future interface. Java’s Future is essentially a container housed to hold the potential results. It gives you methods to let you poll if the results have arrived yet, and when they have, the ability to access the results.

The FacebookLookupService class uses Spring’s RestTemplate to invoke a remote REST point (graph.facebook.com), and then convert the answer into a Page object.

The class is marked with the @Service annotation, making it a candidate for Spring’s component scanning to detect it and add it to the application context.

The findPage method is flagged with Spring’s @Async annotation, indicating it will run on a separate thread. The method’s return type is Future<Page> instead of Page, a requirement for any asynchronous service. This code uses the concrete implementation of AsyncResult to wrap the results of the Facebook query.
