repo tutorials :JavaProjects/WELD_Jboss_CDI

download weld: http://weld.cdi-spec.org/download/

- Dodaj mozliwosc jednoczesnego CDI + JaxRS:

w standalone.sh dodaj:

`JAVA_OPTS="$JAVA_OPTS -Dcom.sun.jersey.server.impl.cdi.lookupExtensionInBeanManager=true"`

- Dodanie JAXRS w aplikacji - zmodyfikuj plik web.xml dodajac konteksty (blad:"Only one JAX-RS Application Class allowed"):
 
`<context-param>`

    `<param-name>resteasy.scan</param-name>`

    `<param-value>false</param-value>`

`</context-param>`

`<context-param>`

    `<param-name>resteasy.scan.providers</param-name>`

    `<param-value>false</param-value>`

`</context-param>`

`<context-param>`

    `<param-name>resteasy.scan.resources</param-name>`

    `<param-value>false</param-value>`

`</context-param>`