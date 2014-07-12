`#!/bin/sh`

`res=` sudo netstat -tunlp | grep 8080 | awk '{print }' | awk -F'/' '{print }' ``

`sudo kill -9 $res`