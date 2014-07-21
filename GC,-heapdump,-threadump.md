# GC

_tomcat/bin/setenv.sh_:

`CATALINA_OPTS="$CATALINA_OPTS ... -Xmx1024m -Xloggc:/tmp/jvm.log -verbose:gc -XX:+PrintGCDateStamps -XX:MaxPermSize=256m"`

# heap dump
`jmap -dump:format=b,file=cheap.bin <pid>`

# thread dump

http://helpx.adobe.com/experience-manager/kb/TakeThreadDump.html

http://atgkid.blogspot.com/2011/12/how-to-take-thread-dumps-and-heap-dumps.html

http://lasithh.wordpress.com/2013/02/20/how-to-get-memory-dump-thread-dump-in-java-programs-in-linux-environment/