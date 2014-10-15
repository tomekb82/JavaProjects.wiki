dodac w pliku bin/standalone.conf opcja java:
JAVA_OPTS="$JAVA_OPTS -agentlib:jdwp=transport=dt_socket,address=8787,server=y,suspend=n"

eclipse
menu kontekstowe:

Debug As-> Debug Configurations... ->  Remote Java Application -> Statistic Bean ->
wybierz: Project, Connection Properties (Host:localhost, Port: 8787)
wybierz Debug