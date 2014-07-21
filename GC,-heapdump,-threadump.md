
# GC

_tomcat/bin/setenv.sh_:
`CATALINA_OPTS="$CATALINA_OPTS ... -Xmx1024m -Xloggc:/tmp/jvm.log -verbose:gc -XX:+PrintGCDateStamps -XX:MaxPermSize=256m"`

# heap dump
`jmap -dump:format=b,file=cheap.bin <pid>`

# thread dump