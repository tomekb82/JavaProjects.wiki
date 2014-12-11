# 
$ npm install express
$ node web-server.js

$ cat web-server.js 
var express = require("express"),
  app     = express(),
  port    = parseInt(process.env.PORT, 10) || 8080;

app.configure(function(){
  app.use(express.methodOverride());
  app.use(express.bodyParser());
  app.use(express.static(__dirname + '/'));
  app.use(app.router);
});

app.listen(port);
console.log('Now serving the app at http://localhost:' + port + '/app');


# problem z bin/www

$ node ./bin/www

module.js:340
    throw err;
          ^
Error: Cannot find module '/home/tomekb/Desktop/REST/bin/www'
    at Function.Module._resolveFilename (module.js:338:15)
    at Function.Module._load (module.js:280:25)
    at Function.Module.runMain (module.js:497:10)
    at startup (node.js:119:16)
    at node.js:906:3


Nalezy uruchomic nie przez npm start, ale bezposrednio wywolac skrypt: $ node bin/www.js
$ cat bin/www.js 
#!/usr/bin/env node
var debug = require('debug')('{name}');
var app = require('../nodetest2/app');
app.set('port', process.env.PORT || 3000);

var server = app.listen(app.get('port'), function() {
  debug('Express server listening on port ' + server.address().port);
});

gdzie '../nodetest2/app' to sicezka do glwonego pliku aplikacji node

