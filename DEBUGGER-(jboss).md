dodac w pliku bin/standalone.conf opcja java:
JAVA_OPTS="$JAVA_OPTS -agentlib:jdwp=transport=dt_socket,address=8787,server=y,suspend=n"

eclipse
menu kontekstowe:

Debug As-> Debug Configurations... ->  Remote Java Application -> Statistic Bean ->
wybierz: Project, Connection Properties (Host:localhost, Port: 8787)
wybierz Debug

===========================================

tomcat:

    Step 1: CATALINA_OPTS="-Xdebug -Xrunjdwp:transport=dt_socket,address=8000,server=y,suspend=n"

    Step 2: JPDA_OPTS="-agentlib:jdwp=transport=dt_socket,address=8000,server=y,suspend=n"

    Step 3: Run Tomcat from command prompt like below: catalina.sh jpda start

    Step 4: Then in the eclipse create a debug configuration
        Give any name for configuration.
        Give the project name.
        Give the connection type as Standard(Socket Attach)
        host as localhost
        port as 8000( or any port number , but that should be same in other places also).
