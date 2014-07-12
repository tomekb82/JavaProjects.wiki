#!/bin/sh

res=` sudo netstat -tunlp | grep 8080 | awk '{print $7}' | awk -F'/' '{print $1}' `
sudo kill -9 $res