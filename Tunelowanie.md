ssh -L {port_localhost}:{adres_zew}:{port_zew} {host_przez_ktory_polaczenie}

przykladowo:

ssh -L 1433:192.169.1.1:1433 bob@1.2.3.4

$ ssh -L 8888:192.168.22.55:8080 bob@5.4.2.1

przegladarka: localhost:8888

ssh -N -L \*:1433:192.168.132.121:1433 bob@5.4.2.1
ssh -N -L \*:8000:5.4.2.1:11223 bob@5.4.2.1     ----> debug tomcat (sprawdzenie: telnet localhost 8000)

**- tunelowanie z domeną:**

ssh -N -L \*:1299:moja.domena.net:80 bob@5.4.2.1

$ cat vim /etc/hosts
...
192.111.112.12  moja.domena.net